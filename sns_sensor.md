## Bài tập: Trace chuỗi gọi để hiểu `this` trong `sns_impact_detection_inst_notify_event()`

**Mục tiêu:** Bạn xác định được “framework gọi vào đâu” và vì sao tham số `this` trong `sns_impact_detection_sensor_instance.c` lại đúng là `sns_sensor_instance*` của instance đang được xử lý.

### Việc làm (làm trong code hiện có, không sửa gì)
1. Tìm 2 “vtable/dispatch table” của impact_detection:
   - `sns_impact_detection_api` trong `chip_code/.../impact_detection/src/sns_impact_detection_sensor.c`
   - `sns_impact_detection_sensor_instance_api` trong `chip_code/.../impact_detection/src/sns_impact_detection_sensor_instance.c`

2. Tìm chỗ framework **lưu** 2 vtable đó vào object `sns_sensor`:
   - Mở `chip_code/.../ssc/framework/src/sns_sensor.c`
   - Xác định các dòng gán kiểu:
     - `sensor->sensor.sensor_api = ...`
     - `sensor->sensor.instance_api = ...`

3. Tìm chỗ framework **dispatch** event và gọi `notify_event()`:
   - Mở `chip_code/.../ssc/framework/src/sns_es_process.c`
   - Tìm hàm xử lý event cho:
     - sensor-level: gọi `sensor->sensor.sensor_api->notify_event(...)`
     - instance-level: gọi `instance->sensor->sensor.instance_api->notify_event(...)`
   - Ghi lại chỗ framework **cast** và truyền tham số:
     - `(sns_sensor_instance*)instance` (cho instance)

4. Tìm chỗ framework gán liên kết “instance -> sensor”:
   - Mở `chip_code/.../ssc/framework/src/sns_sensor_instance.c`
   - Tìm dòng set kiểu: `instance->sensor = ...` (để instance biết sensor của nó là ai)

5. Tìm chỗ framework tạo instance khi client cấu hình:
   - Mở `chip_code/.../impact_detection/src/sns_impact_detection_sensor.c`
   - Xem `sns_impact_detection_set_client_request(...)`
   - Ghi lại chỗ gọi:
     - `this->cb->create_instance(...)`
     - và sau đó gọi `this->instance_api->set_client_config(...)`

### Nộp bài
1. Vẽ sơ đồ chuỗi gọi theo thứ tự (box-arrow) gồm ít nhất 6 bước sau:
   - `sns_fw_init()` → `register_sensors()` → `sns_impact_detection_register()`
   - (framework lưu vtable) trong `sns_sensor.c`
   - `sns_impact_detection_set_client_request()` → `create_instance` → `inst_init` (tên hàm inst init của bạn)
   - Khi có event: `sns_es_process.c` → gọi `sns_impact_detection_inst_notify_event()` với `this`

2. Trả lời 4 câu ngắn (1-2 dòng/câu):
   - `this` trong `sns_impact_detection_inst_notify_event()` đến từ đâu? (trỏ tới cái gì)
   - Framework lưu `sns_sensor_api`/`sns_sensor_instance_api` ở đâu?
   - Framework gọi `notify_event()` bằng biểu thức nào?
   - Vì sao instance-level callback có thể truy cập `this->sensor->sensor.instance_api`?

Nếu bạn muốn, mình có thể chấm theo “đúng vị trí code” (bạn gửi bạn đã tìm được các hàm/dòng gán/câu gọi dispatch nào).