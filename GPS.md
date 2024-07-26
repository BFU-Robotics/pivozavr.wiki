1. Клонировать [репозиторий](https://github.com/ros-navigation/navigation2_tutorials) с примерами для Nav2  
2. Установить доп. пакеты:
```
sudo apt install ros-humble-nav2-common
sudo apt install ros-humble-nav2-core
sudo apt install ros-humble-nav2-behaviors
```

Ublox `ros2 launch ublox_gps ublox_gps_node_zedf9p-launch.py`  
3. Пакеты `nav2_pure_pursuit_controller` и `nav2_sms_behavior` могут не компилится, поэтому его следует убрать из `src`.
4. Запустить `ros2 launch nav2_gps_waypoint_follower_demo dual_ekf_navsat.launch.py`.
Файл настроек `dual_ekf_navsat_params.yaml`. Нужно подключить данные от imu и от колесной одометрии.
```
x, y, z
roll, pitch, yaw
vx, vy, vz
vroll, vpitch, vyaw
ax, ay, az
```
Выставить `use_sim_time = False` ОБЯЗАТЕЛЬНО. Иначе ekf_node не работает.
5. Запустить `ros2 launch nav2_gps_waypoint_follower_demo mapviz.launch.py`.  
Понадобится конфигурация робота, загрузить ее командой `ros2 launch pivozavr_description description.launch.py`.  
6. Запуск узла Ublox `ros2 launch ublox_gps ublox_gps_node_zedf9p-launch.py` (см. [репозиторий](https://github.com/gokulp01/ros2-ublox-zedf9p)).  
Для настройки Ublox нужен Ublox-center, его можно установить через wine. [Инструкция](https://www.ardusimple.com/how-to-use-ardusimple-kit-and-u-center-in-ubuntu/)

```
sudo apt install rtklib
str2str -in ntrip://spb5877:xp6tedtp@5.35.12.7:2102/KLNG -out serial://ttyUSB0:9600:8:n:1
```