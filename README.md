<img width="1341" height="868" alt="image" src="https://github.com/user-attachments/assets/c4b26182-d192-4731-ab77-99321c5f8118" /># XHR-Assignment-1
# Assignments1
## AAE5303 Environment Setup Report

### 1. System Information
* **Laptop model:** HONOR Magicbook16
* **CPU / RAM:** AMD Ryzen 7 5800H with Radeon Graphics
* **Host OS:** Windows 11
* **Linux/ROS environment type:** WSL2 Ubuntu22.04

### 2. Python Environment Check
#### 2.1 Steps Taken
I use Python venv bring virtual environment, because the dependent libraries installed too slow, in order to accelerate to download, change the PIP source to the tsinghua mirror: https://pypi.tuna.tsinghua.edu.cn/simple.
All subsequent tests will be conducted in the virtual environment.venv.

#### Key commands:
```bash
cd /root
git clone https://github.com/qmohsu/PolyU-AAE5303-env-smork-test.git
cd PolyU-AAE5303-env-smork-test

python3 -m venv .venv
source .venv/bin/activate

python -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
python -m pip config set global.trusted-host pypi.tuna.tsinghua.edu.cn

python -m pip install -U pip setuptools wheel
python -m pip install -r requirements.txt

python3 -m venv .venv
source .venv/bin/activate

python -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
python -m pip config set global.trusted-host pypi.tuna.tsinghua.edu.cn

python -m pip install -U pip setuptools wheel
python -m pip install -r requirements.txt
```
#### 2.2 Test Results
Both the basic environment and the 3D point cloud pipeline passed successfully.

#### Key commands:
```bash
cd /root/PolyU-AAE5303-env-smork-test
source .venv/bin/activate
python scripts/test_python_env.py
```

#### Actual Output:
```text
========================================
AAE5303 Environment Check (Python + ROS)
Goal: help you verify your environment and understand what each check means.
========================================

Step 1: Environment snapshot
  Why: We capture platform/Python/ROS variables to diagnose common setup mistakes (especially mixed ROS env).
Step 2: Python version
  Why: The course assumes Python 3.10+; older versions often break package wheels.
...

=== Summary ===
✅ Environment: {
  "platform": "Linux-6.6.87.2-microsoft-standard-WSL2-x86_64-with-glibc2.35",
  "python": "3.10.12",
  "executable": "/root/PolyU-AAE5303-env-smork-test/.venv/bin/python",
  "cwd": "/root/PolyU-AAE5303-env-smork-test",
  "ros": {
    "ROS_VERSION": "2",
    "ROS_DISTRO": "humble",
    "ROS_ROOT": null,
    "ROS_PACKAGE_PATH": null,
    "AMENT_PREFIX_PATH": "/opt/ros/humble",
    "CMAKE_PREFIX_PATH": null
  }
}
✅ Python version OK: 3.10.12
✅ Module 'numpy' found (v2.2.6).
✅ Module 'scipy' found (v1.15.3).
✅ Module 'matplotlib' found (v3.10.8).
✅ Module 'cv2' found (v4.13.0).
✅ Module 'rclpy' found (vunknown).
✅ numpy matrix multiply OK.
✅ numpy version 2.2.6 detected.
✅ scipy FFT OK.
✅ scipy version 1.15.3 detected.
✅ matplotlib backend OK (Agg), version 3.10.8.
✅ OpenCV OK (v4.13.0), decoded sample image 128x128.
✅ Open3D OK (v0.19.0), NumPy 2.2.6.
✅ Open3D loaded sample PCD with 8 pts and completed round-trip I/O.
✅ ROS 2 CLI OK: /opt/ros/humble/bin/ros2
✅ ROS 1 tools not found (acceptable if ROS 2 is installed).
✅ colcon found: /usr/bin/colcon
✅ ROS 2 workspace build OK (env_check_pkg).
✅ ROS 2 runtime OK: talker and listener exchanged messages.
✅ Binary 'python3' found at /root/PolyU-AAE5303-env-smork-test/.venv/bin/python3

All checks passed. You are ready for AAE5303 🚀
✅ Python + ROS environment checks: PASS
```
#### Screenshot
<img width="1341" height="868" alt="image" src="https://github.com/user-attachments/assets/ac8052b1-98c0-4a43-bd0f-21f377704fae" />

### 3. ROS 2 Workspace Check
#### 3.1 Build the workspace
The ROS workspace here is consistent with ros2_ws/env_check_pkg in the environment check repository

#### Key commands:
```bash
cd /root/PolyU-AAE5303-env-smork-test/ros2_ws
set +u
source /opt/ros/humble/setup.bash
colcon build --packages-select env_check_pkg
```
#### Build Output Summary:
```text
Starting >>> env_check_pkg
...
[100%] Built target listener
-- Install configuration: ""
-- Installing: /root/PolyU-AAE5303-env-smork-test/ros2_ws/install/env_check_pkg/lib/env_check_pkg/talker
-- Installing: /root/PolyU-AAE5303-env-smork-test/ros2_ws/install/env_check_pkg/lib/env_check_pkg/listener
-- Installing: /root/PolyU-AAE5303-env-smork-test/ros2_ws/install/env_check_pkg/share/env_check_pkg/launch/env_check.launch.py
...

Finished <<< env_check_pkg [19.7s]

Summary: 1 package finished [19.9s]
```
#### 3.2 Run talker and listener
Here, in env_check_pkg, the C++ executable file is used in conjunction with the launch file instead of talker.py/ listen.py. Therefore, I run it in the launch mode recommended by README

#### Commands:
```bash
cd /root/PolyU-AAE5303-env-smork-test/ros2_ws
set +u
source /opt/ros/humble/setup.bash
source install/setup.bash

ros2 launch env_check_pkg env_check.launch.py
```
#### Build Output Summary:
```text

[INFO] [talker]: Publishing: 'AAE5303 hello #0'
[INFO] [listener]: I heard: 'AAE5303 hello #0'
[INFO] [talker]: Publishing: 'AAE5303 hello #1'
[INFO] [listener]: I heard: 'AAE5303 hello #1'

```

### 4. Problems Encountered and How I Solved Them
#### Issue 1: Permission denied when accessing the ROS environment check repo
Cause / diagnosis:The environment check repository had been cloned into the root user’s home directory (/root/PolyU-AAE5303-env-smork-test), but I was working in WSL2 as a normal user (xionghaoran). Normal users do not have permission to access /root, so attempting to run commands like cd /root/PolyU-AAE5303-env-smork-test resulted in a Permission denied error.
Fix: I used sudo bash -lc '...' to temporarily run the commands as the root user when I needed to access the repository under /root. This allowed me to enter the directory and run the smoke tests with the correct permissions.
```bash
sudo bash -lc 'cd /root/PolyU-AAE5303-env-smork-test && set +u && source /opt/ros/humble/setup.bash && source .venv/bin/activate && python scripts/run_smoke_tests.py'

sudo cp -a /root/PolyU-AAE5303-env-smork-test ~/PolyU-AAE5303-env-smork-test
sudo chown -R "$USER:$USER" ~/PolyU-AAE5303-env-smork-test
```
#### Issue 2: ROS 2 setup.bash reporting unbound variable and dump_bash_state errors
Cause / diagnosis: When sourcing /opt/ros/humble/setup.bash in a “strict” shell.
The first issue came from set -u (nounset): undefined variables such as AMENT_TRACE_SETUP_FILES cause hard errors. The second message was from some external shell hook trying to call a dump_bash_state function which does not exist in this environment. These did not indicate a broken ROS installation, but they did interfere with sourcing the environment script under strict settings.

**Fix:**Before sourcing the ROS 2 environment, I disabled set -u so that unset variables would not cause the script to fail. The dump_bash_state message was confirmed to be harmless and did not prevent ros2 or colcon from working.
```bash
set +u
source /opt/ros/humble/setup.bash
```
### 5. Use of Generative AI (Required)
#### 5.1 Exact prompt you asked
Your prompt: "[I modified the filename but it still shows a red X" (accompanied by a screenshot of the terminal error)](https://github.com/qmohsu/PolyU-AAE5303-env-smork-test configuration for me this project need all the tools rely on libraries, including ros2 etc).At the same time, if some dependencies download too slowly, you can change the source.

#### 5.2 Key helpful part of the AI's answer
To address the permission issue preventing access to `/root` and resolve shell strictness warnings, the process involved relocating the repository, adjusting environment settings, setting up a virtual environment with a pip mirror, installing dependencies, and successfully running the smoke tests to achieve a PASS result.
#### 5.3 What you changed or ignored and why
I accepted the idea of using sudo bash -lc '...' when working in /root, but I also noted the more robust long‑term approach of copying the repository into my own home directory and fixing the ownership.
For the ROS 2 environment, I applied set +u only around the source /opt/ros/humble/setup.bash step instead of disabling strict shell options globally, to keep my shell behavior as safe as possible.
I treated the dump_bash_state not found message as informational rather than something to “over‑fix”, after confirming that ros2 and colcon both worked correctly.
#### 5.4 Final solution you applied
The final workflow that made everything pass was:
```bash
# Run the complete smoke test as root, with ROS 2 and the Python venv
sudo bash -lc '
  cd /root/PolyU-AAE5303-env-smork-test && \
  set +u && \
  source /opt/ros/humble/setup.bash && \
  source .venv/bin/activate && \
  python scripts/run_smoke_tests.py
'
```
### 6. Reflection
This environment setup process showed me how many layers are involved in a robotics toolchain: Linux permissions, Python virtual environments, ROS 2 installation, build tools like colcon, and even subtle shell configuration options such as set -u. I learned to read error messages more carefully—for example, distinguishing between a real ROS failure and a shell strict‑mode warning or a harmless dump_bash_state message. Working through permission issues and build failures gave me more confidence that I can debug ROS/Python problems systematically rather than just reinstalling everything. Next time, I would start by checking the repository location, user permissions, and environment sourcing order earlier, and I would document my steps as I go so that I can reproduce or explain my setup more easily.

### 7. Declaration
✅ I confirm that I performed this setup myself and all screenshots/logs reflect my own environment.

### Name: [XIONG Haoran]

### Student ID: [25049841G]

### Date: 2026-01-23
