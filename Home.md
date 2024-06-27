# Welcome to the micro-ROS-demos-platformio wiki

## Increase middleware memory allocation

Do not use cyclonedds. It does not support micro-ROS service and action.

The default [micro-ROS middleware configuration](https://micro.ros.org/docs/tutorials/advanced/microxrcedds_rmw_configuration/) memory allocation is very limited because most micro-controllers have limited memory.

                "-DRMW_UXRCE_MAX_NODES=1",
                "-DRMW_UXRCE_MAX_PUBLISHERS=10",
                "-DRMW_UXRCE_MAX_SUBSCRIPTIONS=5",
                "-DRMW_UXRCE_MAX_SERVICES=1",
                "-DRMW_UXRCE_MAX_CLIENTS=1",
                "-DRMW_UXRCE_MAX_HISTORY=4",

Each ros2 action server needs three services. To run ros2 action servers, you will need to increase middle ware configuration with custom meta. There is a sample meta at firmware/action.meta. You may add this with "board_microros_user_meta = action.meta" to board configuration in platformio.ini. Then clean and rebuld the micro-ROS lib with "pio run -e esp32 -t clean_microros" "pio run -e esp32 -t upload".

    {
        "names": {
            "rmw_microxrcedds": {
                "cmake-args": [
                    "-DRMW_UXRCE_MAX_NODES=2",
                    "-DRMW_UXRCE_MAX_PUBLISHERS=10",
                    "-DRMW_UXRCE_MAX_SUBSCRIPTIONS=10",
                    "-DRMW_UXRCE_MAX_SERVICES=6",
                    "-DRMW_UXRCE_MAX_CLIENTS=2",
                    "-DRMW_UXRCE_MAX_HISTORY=2",
                ]
            }
        }
    }

[paramter server](https://micro.ros.org/docs/tutorials/programming_rcl_rclc/parameters/) The parameter server uses five services and an optional publisher.

## Add two int service demo

Uncomment the line "#define ADDTWO_SERVICE" in board configuration file.

    ros2 service call <service_name> <service_type> <arguments>
    ros2 interface show <type_name>

    ros2 service call /addtwoints example_interfaces/srv/AddTwoInts "{ a: 12, b: 13 }"

    ubuntu@cc187:~$ ros2 node info /esp32
    /esp32
    Subscribers:
        /cmd_vel: geometry_msgs/msg/Twist
    Publishers:
        /battery: sensor_msgs/msg/BatteryState
        /imu/data: sensor_msgs/msg/Imu
        /odom/unfiltered: nav_msgs/msg/Odometry
    Service Servers:
        /addtwoints: example_interfaces/srv/AddTwoInts
    Service Clients:

    Action Servers:

    Action Clients:

    ubuntu@cc187:~$ ros2 service list -t
    /addtwoints [example_interfaces/srv/AddTwoInts]

    ubuntu@cc187:~$ ros2 interface show example_interfaces/srv/AddTwoInts
    int64 a
    int64 b
    ---
    int64 sum

    ubuntu@cc187:~$ ros2 service call /addtwoints example_interfaces/srv/AddTwoInts "{ a: 12, b: 23 }"
    requester: making request: example_interfaces.srv.AddTwoInts_Request(a=12, b=23)

    response:
    example_interfaces.srv.AddTwoInts_Response(sum=35)

## Fibonacci action server demo

Uncomment the line "#define FIBONACCI_SERVER" in board configuration file.

    ros2 action send_goal <action_name> <action_type> <values>

    ros2 action send_goal /fibonacci example_interfaces/action/Fibonacci "{ order: 3}"

    ubuntu@cc187:~$ ros2 node info /esp32
    /esp32
    Subscribers:
        /cmd_vel: geometry_msgs/msg/Twist
    Publishers:
        /battery: sensor_msgs/msg/BatteryState
        /imu/data: sensor_msgs/msg/Imu
        /odom/unfiltered: nav_msgs/msg/Odometry
    Service Servers:

    Service Clients:

    Action Servers:
        /fibonacci: example_interfaces/action/Fibonacci
    Action Clients:

    ubuntu@cc187:~$ ros2 action list -t
    /fibonacci [example_interfaces/action/Fibonacci]

    ubuntu@cc187:~$ ros2 interface show example_interfaces/action/Fibonacci
    # Goal
    int32 order
    ---
    # Result
    int32[] sequence
    ---
    # Feedback
    int32[] sequence

    ubuntu@cc187:~$ ros2 action send_goal /fibonacci example_interfaces/action/Fibonacci "{ order: 3}"
    Waiting for an action server to become available...
    Sending goal:
        order: 3

    Goal accepted with ID: 9b8e5cc5668e45508fdbb21b6458bbda

    Result:
        sequence:
    - 0
    - 1
    - 1
    - 2

    Goal finished with status: SUCCEEDED
