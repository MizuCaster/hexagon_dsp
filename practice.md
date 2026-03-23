Hiểu rồi: bạn muốn tự “code C mini” để nắm khái niệm vtable/registration/object pointer (`this`) trước khi quay lại đọc framework.

Dưới đây là một **mini C simulation** mô phỏng đúng ý tưởng SNS:
- Có **registration table** chứa hàm `register_sensor`
- `register_sensor()` cung cấp 2 “vtable”:
  - `sensor_api` (callback mức sensor)
  - `instance_api` (callback mức instance)
- Framework lưu 2 vtable đó vào “object” `sensor`
- Khi “client bật sensor/config”, framework tạo `instance`
- Khi có “event”, framework gọi `instance_api->notify_event(instance)` và `this` chính là pointer tới instance.

## Bài tập mini C (1 file)
Tạo `main.c` và dán toàn bộ code dưới đây:

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>

typedef int sns_rc;
enum { SNS_RC_SUCCESS = 0, SNS_RC_FAILED = 1 };

struct sensor;
struct sensor_instance;

/* "Virtual table" types */
typedef struct sensor_api {
  sns_rc (*notify_event)(struct sensor *this_sensor);
  sns_rc (*set_client_request)(struct sensor *this_sensor, bool on);
} sensor_api;

typedef struct sensor_instance_api {
  sns_rc (*init)(struct sensor_instance *this_inst);
  sns_rc (*set_client_config)(struct sensor_instance *this_inst, bool on);
  sns_rc (*notify_event)(struct sensor_instance *this_inst);
} sensor_instance_api;

/* Object types */
typedef struct sensor {
  const sensor_api *api;
  const sensor_instance_api *instance_api;

  struct sensor_instance *active_instance; /* simplified */
} sensor;

typedef struct sensor_instance {
  sensor *parent_sensor; /* similar to instance->sensor in SNS */
  bool enabled;
} sensor_instance;

/* ---- Framework-side storage/dispatch (simulated) ---- */

typedef struct register_cb {
  sns_rc (*init_sensor)(sensor_api const *sensor_api,
                         sensor_instance_api const *instance_api);
} register_cb;

static sensor g_sensor; /* simulate one sensor type for simplicity */

static sns_rc fw_init_sensor(sensor_api const *sensor_api,
                              sensor_instance_api const *instance_api)
{
  g_sensor.api = sensor_api;
  g_sensor.instance_api = instance_api;
  g_sensor.active_instance = NULL;
  return SNS_RC_SUCCESS;
}

/* ---- Application-side (your module) ---- */
/* We will call these via function pointer tables */

static sns_rc my_sensor_notify_event(sensor *this_sensor)
{
  printf("[sensor notify] this_sensor=%p (sensor)\n", (void*)this_sensor);
  return SNS_RC_SUCCESS;
}

static sensor_instance* fw_create_instance_if_needed(sensor *this_sensor)
{
  if (this_sensor->active_instance != NULL) return this_sensor->active_instance;

  sensor_instance *inst = (sensor_instance*)calloc(1, sizeof(*inst));
  inst->parent_sensor = this_sensor;
  this_sensor->active_instance = inst;
  return inst;
}

static sns_rc my_set_client_request(sensor *this_sensor, bool on)
{
  if (!on) {
    /* flush/remove simplified */
    if (this_sensor->active_instance) {
      free(this_sensor->active_instance);
      this_sensor->active_instance = NULL;
    }
    printf("[set_client_request] turned OFF, instance removed\n");
    return SNS_RC_SUCCESS;
  }

  /* ON: create instance if needed, then call instance_api->set_client_config */
  sensor_instance *inst = fw_create_instance_if_needed(this_sensor);
  if (inst == NULL) return SNS_RC_FAILED;

  if (inst->enabled == false) {
    /* first time init */
    if (this_sensor->instance_api && this_sensor->instance_api->init)
      this_sensor->instance_api->init(inst);
  }

  if (this_sensor->instance_api && this_sensor->instance_api->set_client_config)
    this_sensor->instance_api->set_client_config(inst, on);

  return SNS_RC_SUCCESS;
}

static sns_rc my_inst_init(sensor_instance *this_inst)
{
  printf("[inst init] this_inst=%p parent_sensor=%p\n",
         (void*)this_inst, (void*)this_inst->parent_sensor);
  this_inst->enabled = false;
  return SNS_RC_SUCCESS;
}

static sns_rc my_inst_set_client_config(sensor_instance *this_inst, bool on)
{
  this_inst->enabled = on;
  printf("[set_client_config] inst=%p enabled=%d\n",
         (void*)this_inst, (int)this_inst->enabled);
  return SNS_RC_SUCCESS;
}

static sns_rc my_inst_notify_event(sensor_instance *this_inst)
{
  printf("[inst notify_event] this_inst=%p enabled=%d parent_sensor=%p\n",
         (void*)this_inst, (int)this_inst->enabled, (void*)this_inst->parent_sensor);

  /* show that we can reach sensor_api via parent_sensor */
  if (this_inst->parent_sensor && this_inst->parent_sensor->api) {
    this_inst->parent_sensor->api->notify_event(this_inst->parent_sensor);
  }
  return SNS_RC_SUCCESS;
}

/* Provide vtables (dispatch tables) */
static const sensor_instance_api my_instance_api = {
  .init = &my_inst_init,
  .set_client_config = &my_inst_set_client_config,
  .notify_event = &my_inst_notify_event
};

static const sensor_api my_sensor_api = {
  .notify_event = &my_sensor_notify_event,
  .set_client_request = &my_set_client_request
};

/* Sensor registration function (what SNS has as sns_impact_detection_register) */
static sns_rc my_register_sensor(register_cb const *register_api)
{
  return register_api->init_sensor(&my_sensor_api, &my_instance_api);
}

/* ---- Registration table ---- */
typedef sns_rc (*register_sensors_fn)(register_cb const *cb);

typedef struct register_entry {
  register_sensors_fn func;
} register_entry;

static const register_entry registry[] = {
  { .func = my_register_sensor }
};

/* ---- Simulated framework init and event dispatch ---- */

static void framework_init(void)
{
  register_cb reg_cb = {
    .init_sensor = &fw_init_sensor
  };

  for (size_t i = 0; i < sizeof(registry)/sizeof(registry[0]); i++) {
    registry[i].func(&reg_cb);
  }
}

static void framework_client_on(void)
{
  if (!g_sensor.api) {
    printf("Sensor not initialized.\n");
    return;
  }
  g_sensor.api->set_client_request(&g_sensor, true);
}

static void framework_client_off(void)
{
  if (!g_sensor.api) return;
  g_sensor.api->set_client_request(&g_sensor, false);
}

static void framework_fire_event(void)
{
  /* In SNS, event service finds dst_instance and calls instance_api->notify_event(instance). */
  if (g_sensor.active_instance && g_sensor.instance_api) {
    g_sensor.instance_api->notify_event(g_sensor.active_instance);
  } else {
    printf("[framework] No active instance, event ignored.\n");
  }
}

int main(void)
{
  framework_init();
  printf("---- client ON ----\n");
  framework_client_on();

  printf("---- event ----\n");
  framework_fire_event();

  printf("---- client OFF ----\n");
  framework_client_off();

  printf("---- event after OFF ----\n");
  framework_fire_event();

  return 0;
}
```

## Chạy thử
```bash
gcc -std=c11 -Wall -Wextra main.c -o sim
./sim
```

## Bạn cần trả lời được (bài tập tự kiểm tra)
1. Dòng nào chứng minh “`this` trong `notify_event` chính là pointer tới instance”?
   - Đó là print trong `my_inst_notify_event(sensor_instance *this_inst)` (hãy xem địa chỉ `%p`).
2. Registration table nằm ở đâu trong mini?
   - `static const register_entry registry[] = { ... }`
3. “Framework lưu vtable vào object sensor” ở đâu?
   - `fw_init_sensor()` gán `g_sensor.api` và `g_sensor.instance_api`.
4. Khi client ON, instance được tạo ở đâu?
   - `fw_create_instance_if_needed()` được gọi trong `my_set_client_request()`.

## Nâng cấp bài tập (không bắt buộc)
- Thêm “cơ chế nhiều instance” (ví dụ 2 instance cho 2 client khác nhau), lưu trong mảng thay vì chỉ `active_instance`.
- Khi event đến, chọn instance đúng theo “dst_instance_id” (mô phỏng giống cách SNS event service chọn instance).

Nếu bạn muốn, bạn nói mình bạn muốn nâng cấp theo hướng nào: “nhiều instance” hay “mô phỏng thêm flush/remove”?


Được. Mình sẽ đưa bạn **bài tập mini-C** (đúng tinh thần SNS: registration table + vtable dispatch + `this` là con trỏ object được framework truyền vào). Bạn tự gõ lại code từ khung dưới và điền TODO.

## Đề bài (self-code)
1. Tạo `registry[]` chứa hàm `register_sensor(...)` (giống `sns_static_sensors_list`).
2. `fw_init()` duyệt `registry` và gọi `register_sensor(&reg_cb)`.
3. `register_sensor()` cung cấp 2 vtable:
   - `sensor_api` (gọi `set_client_request`, `notify_event` mức sensor)
   - `instance_api` (gọi `init`, `set_client_config`, `notify_event` mức instance)
4. Khi client ON (bật sensor) framework tạo `instance`.
5. Khi event tới (fire_event) framework chọn đúng `instance` rồi gọi:
   - `instance_api->notify_event(instance)`
6. Trong `notify_event(instance)` in ra:
   - địa chỉ `this` (instance pointer)
   - địa chỉ `this->parent_sensor` để chứng minh instance “truy ngược lên sensor object” được.

## Code skeleton (bạn tự điền TODO)
Tạo `main.c`, dán nguyên file này rồi tự hoàn thành TODO:

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>

typedef int sns_rc;
enum { SNS_RC_SUCCESS = 0, SNS_RC_FAILED = 1 };

struct sensor;
struct sensor_instance;

/* Vtable-like APIs (function pointer tables) */
typedef struct sensor_api {
  sns_rc (*set_client_request)(struct sensor *this_sensor, bool on);
  sns_rc (*notify_event)(struct sensor *this_sensor);
} sensor_api;

typedef struct sensor_instance_api {
  sns_rc (*init)(struct sensor_instance *this_inst);
  sns_rc (*set_client_config)(struct sensor_instance *this_inst, bool on);
  sns_rc (*notify_event)(struct sensor_instance *this_inst);
} sensor_instance_api;

/* Object-like structs */
typedef struct sensor {
  const sensor_api *api;
  const sensor_instance_api *instance_api;

  struct sensor_instance *instances[4]; /* simple: up to 4 clients */
} sensor;

typedef struct sensor_instance {
  sensor *parent_sensor;
  int client_id;
  bool enabled;
} sensor_instance;

/* Registration callback concept */
typedef struct register_cb {
  sns_rc (*init_sensor)(const sensor_api *sensor_api,
                         const sensor_instance_api *instance_api);
} register_cb;

/* --------- Framework simulation storage --------- */
static sensor g_sensor;

/* Framework init_sensor: store vtables into sensor object */
static sns_rc fw_init_sensor(const sensor_api *sensor_api,
                              const sensor_instance_api *instance_api)
{
  g_sensor.api = sensor_api;
  g_sensor.instance_api = instance_api;
  for (int i = 0; i < 4; i++) g_sensor.instances[i] = NULL;
  return SNS_RC_SUCCESS;
}

/* "Registration function" signature like sns_*_register */
typedef sns_rc (*register_sensor_fn)(const register_cb *cb);

/* --------- Your module vtable implementations --------- */

static sns_rc my_sensor_notify_event(struct sensor *this_sensor)
{
  printf("[sensor notify] this_sensor=%p\n", (void*)this_sensor);
  return SNS_RC_SUCCESS;
}

static sensor_instance* fw_get_instance(int client_id)
{
  if (client_id < 0 || client_id >= 4) return NULL;
  return g_sensor.instances[client_id];
}

static sensor_instance* fw_create_instance_if_needed(int client_id)
{
  sensor_instance *inst = fw_get_instance(client_id);
  if (inst) return inst;

  inst = (sensor_instance*)calloc(1, sizeof(*inst));
  if (!inst) return NULL;

  inst->parent_sensor = &g_sensor;
  inst->client_id = client_id;
  inst->enabled = false;

  g_sensor.instances[client_id] = inst;

  /* Call instance_api->init if exists */
  if (g_sensor.instance_api && g_sensor.instance_api->init) {
    g_sensor.instance_api->init(inst);
  }
  return inst;
}

static sns_rc my_instance_notify_event(struct sensor_instance *this_inst)
{
  /* Here 'this_inst' is the 'this' equivalent */
  printf("[inst notify_event] this=%p client_id=%d enabled=%d parent_sensor=%p\n",
         (void*)this_inst, this_inst->client_id, (int)this_inst->enabled,
         (void*)this_inst->parent_sensor);

  /* Show you can call back to sensor API via parent sensor */
  if (this_inst->parent_sensor && this_inst->parent_sensor->api) {
    this_inst->parent_sensor->api->notify_event(this_inst->parent_sensor);
  }
  return SNS_RC_SUCCESS;
}

static sns_rc my_instance_init(struct sensor_instance *this_inst)
{
  printf("[inst init] this=%p client_id=%d\n", (void*)this_inst, this_inst->client_id);
  return SNS_RC_SUCCESS;
}

static sns_rc my_instance_set_client_config(struct sensor_instance *this_inst, bool on)
{
  this_inst->enabled = on;
  printf("[inst set_client_config] this=%p enabled=%d\n",
         (void*)this_inst, (int)on);
  return SNS_RC_SUCCESS;
}

/* sensor set_client_request: ON creates instance + config, OFF destroys */
static sns_rc my_set_client_request(struct sensor *this_sensor, bool on)
{
  (void)this_sensor;
  /* For demo: use global CURRENT_CLIENT_ID set by framework */
  extern int CURRENT_CLIENT_ID;
  int id = CURRENT_CLIENT_ID;

  if (!on) {
    sensor_instance *inst = fw_get_instance(id);
    if (inst) {
      free(inst);
      g_sensor.instances[id] = NULL;
      printf("[set_client_request] OFF: instance freed for client_id=%d\n", id);
    } else {
      printf("[set_client_request] OFF: no instance for client_id=%d\n", id);
    }
    return SNS_RC_SUCCESS;
  }

  sensor_instance *inst = fw_create_instance_if_needed(id);
  if (!inst) return SNS_RC_FAILED;

  /* Call instance_api->set_client_config */
  if (g_sensor.instance_api && g_sensor.instance_api->set_client_config) {
    return g_sensor.instance_api->set_client_config(inst, true);
  }
  return SNS_RC_SUCCESS;
}

/* Provide vtables for framework */
static const sensor_api my_sensor_api = {
  .set_client_request = &my_set_client_request,
  .notify_event = &my_sensor_notify_event
};

static const sensor_instance_api my_instance_api = {
  .init = &my_instance_init,
  .set_client_config = &my_instance_set_client_config,
  .notify_event = &my_instance_notify_event
};

/* Registration function: framework calls this during fw_init() */
static sns_rc my_register_sensor(const register_cb *cb)
{
  /* Provide vtables to framework */
  return cb->init_sensor(&my_sensor_api, &my_instance_api);
}

/* --------- Registration table (like sns_static_sensors_list) --------- */
static const register_sensor_fn registry[] = {
  &my_register_sensor
};

static void fw_init(void)
{
  register_cb reg_cb = { .init_sensor = &fw_init_sensor };
  for (size_t i = 0; i < sizeof(registry)/sizeof(registry[0]); i++) {
    registry[i](&reg_cb);
  }
}

/* --------- "Client" actions + event dispatch simulation --------- */
int CURRENT_CLIENT_ID = 0;

static void client_on(int client_id)
{
  CURRENT_CLIENT_ID = client_id;
  g_sensor.api->set_client_request(&g_sensor, true);
}

static void client_off(int client_id)
{
  CURRENT_CLIENT_ID = client_id;
  g_sensor.api->set_client_request(&g_sensor, false);
}

static void fire_event(int client_id)
{
  sensor_instance *inst = fw_get_instance(client_id);
  if (!inst) {
    printf("[framework] event ignored: no instance for client_id=%d\n", client_id);
    return;
  }
  /* Dispatch: this_inst == 'this' in instance callback */
  if (g_sensor.instance_api && g_sensor.instance_api->notify_event) {
    g_sensor.instance_api->notify_event(inst);
  }
}

int main(void)
{
  fw_init();

  printf("=== client 0 ON ===\n");
  client_on(0);

  printf("=== fire event for client 0 ===\n");
  fire_event(0);

  printf("=== client 1 ON ===\n");
  client_on(1);

  printf("=== fire event for client 1 ===\n");
  fire_event(1);

  printf("=== client 0 OFF ===\n");
  client_off(0);

  printf("=== fire event for client 0 again ===\n");
  fire_event(0);

  return 0;
}
```

## Bạn cần tự trả lời khi chạy/nhìn output
1. Dòng nào chứng minh “`this` trong instance callback” chính là instance pointer?
2. Vì sao bạn thấy `parent_sensor=%p` giống với địa chỉ sensor object?
3. Khi `client_off(0)`, vì sao `fire_event(0)` bị ignore?

---

Nếu bạn muốn, mình có thể đổi bài tập thành **“nhiều loại instance khác nhau”** (ví dụ 2 sensor types khác nhau) để bạn thấy registry table chọn đúng module như SNS.
