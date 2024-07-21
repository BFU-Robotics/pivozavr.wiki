1. Клонировать [репозиторий](https://github.com/ros-navigation/navigation2_tutorials) с примерами для Nav2  
2. Установить доп. пакеты:
```
sudo apt install ros-humble-nav2-common
sudo apt install ros-humble-nav2-core
sudo apt install ros-humble-nav2-behaviors
```
3. Пакеты `nav2_pure_pursuit_controller` и `nav2_sms_behavior` могут не компилится, поэтому его следует убрать из `src`.