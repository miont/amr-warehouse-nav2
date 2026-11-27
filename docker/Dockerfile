FROM osrf/ros:jazzy-desktop-full

ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-c"]

# Установка пакетов для навигации, симуляции, EKF и визуализации
RUN apt-get update && apt-get install -y \
    ros-jazzy-navigation2 \
    ros-jazzy-nav2-bringup \
    ros-jazzy-slam-toolbox \
    ros-jazzy-robot-localization \
    ros-jazzy-ros-gz \
    ros-jazzy-teleop-twist-keyboard \
    ros-jazzy-xacro \
    ros-jazzy-joint-state-publisher \
    ros-jazzy-joint-state-publisher-gui \
    ros-jazzy-plotjuggler-ros \
    python3-colcon-common-extensions \
    python3-pip \
    git \
    mesa-utils \
    && rm -rf /var/lib/apt/lists/*

# Создание не-root пользователя (совпадающего с вашим UID/GID на хосте, обычно 1000)
ARG USERNAME=rosdev
ARG USER_UID=1000
ARG USER_GID=$USER_UID

RUN groupadd -f --gid $USER_GID $USERNAME \
    && useradd -o --uid $USER_UID --gid $USER_GID -m $USERNAME \
    && apt-get update && apt-get install -y sudo \
    && echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME \
    && rm -rf /var/lib/apt/lists/*

# Настройка рабочего пространства
ENV ROS_WS=/home/$USERNAME/ros2_ws
RUN mkdir -p $ROS_WS/src && chown -R $USERNAME:$USERNAME /home/$USERNAME

USER $USERNAME
WORKDIR $ROS_WS

# Автоматическая подгрузка окружения ROS 2 при входе в терминал
RUN echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc \
    && echo "if [ -f $ROS_WS/install/setup.bash ]; then source $ROS_WS/install/setup.bash; fi" >> ~/.bashrc \
    && echo "export GZ_SIM_RESOURCE_PATH=$ROS_WS/src" >> ~/.bashrc

CMD ["bash"]
