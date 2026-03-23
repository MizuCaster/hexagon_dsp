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