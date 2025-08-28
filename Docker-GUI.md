# 🐳 SecuSploitX with Docker (GUI Mode)

Welcome to the guide for running **SecuSploitX** in GUI mode using Docker!  
This method gives you a clean, isolated, and portable environment for using all the advanced features of SecuSploitX — without the hassle of dependency hell.

---

## 🌟 Why Use Docker for SecuSploitX GUI?

- **No more dependency problems:** Docker handles everything for you.
- **Cross-platform:** Works the same on Windows, Linux, and macOS.
- **Easy setup & cleanup:** No need to clutter your system.
- **Portable & reproducible:** Run the toolkit anywhere, anytime.

---

## 🚀 Quick Start (One-liner)

```bash
docker build -t secusploitx-gui .
docker run -it --rm -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix secusploitx-gui
```
> **Tip:** For Windows/macOS, see the platform-specific notes below.

---

## 🏗️ Step-by-Step Guide

### 1. Clone the Repository

```bash
git clone https://github.com/AUX-441/SecuSploitX.git
cd SecuSploitX
```

---

### 2. Build the Docker Image

```bash
docker build -t secusploitx-gui .
```
By default, this will install all dependencies and set up the environment for GUI operation.

---

### 3. Run the GUI Container

#### **On Linux (X11):**

```bash
docker run -it --rm \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  secusploitx-gui
```
This launches the GUI and connects it to your desktop.

#### **On Windows/macOS (with X Server):**

1. **Install an X server** (like [VcXsrv](https://sourceforge.net/projects/vcxsrv/) for Windows or [XQuartz](https://www.xquartz.org/) for macOS).
2. **Start your X server** (make sure to allow network connections).
3. **Set DISPLAY variable:**  
   - On Windows (PowerShell):
     ```powershell
     $env:DISPLAY="host.docker.internal:0"
     ```
   - On macOS (Terminal):
     ```bash
     export DISPLAY=host.docker.internal:0
     ```
4. **Run the Docker container:**
   ```bash
   docker run -it --rm -e DISPLAY=host.docker.internal:0 secusploitx-gui
   ```
5. **Allow connections** if prompted by your firewall/X server.

---

## 🖥️ What Happens Next?

- The SecuSploitX GUI will launch inside the Docker container and display on your desktop.
- You have access to all modules, settings, and features in a clean environment.
- No local Python or library conflicts!

---

## 🛠️ Customizing & Persistent Data

- To **save results or configs** outside the container, mount a local folder:
  ```bash
  docker run -it --rm \
    -e DISPLAY=$DISPLAY \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -v $(pwd)/results:/SecuSploitX/results \
    secusploitx-gui
  ```
- You can adjust volumes and environment variables as needed.

---

## 🧩 Troubleshooting

- **GUI not showing?**
  - Check that your X server is running and accepting connections.
  - Make sure the DISPLAY variable matches your system configuration.
  - On Linux, you may need to run `xhost +local:docker` to allow Docker to access your display.

- **Permission denied?**
  - Try running Docker with `sudo` or make sure your user is in the `docker` group.

- **Container exits immediately?**
  - Check the logs for errors (`docker logs <container_id>`) and ensure all dependencies are installed properly in the Dockerfile.

- **Firewall or security software blocking X11?**
  - Allow connections in your firewall or X server settings.

---

## 📦 Example Dockerfile (for Reference)

> The repository includes a prebuilt Dockerfile!  
> If you want to customize or understand it better, here’s a basic structure:

```dockerfile
FROM python:3.13
WORKDIR /SecuSploitX

# Install dependencies
COPY requirements.txt .
RUN pip install -r requirements.txt
RUN apt-get update && apt-get install -y python3-pyqt5 x11-apps

# Copy project files
COPY . .

# Default command to run GUI
CMD ["python", "GUI/application.py"]
```

---

## 🙌 Need Help?

- See the [FAQ](FAQ) or [Home](Home) wiki pages for more tips
- Open an [Issue](https://github.com/AUX-441/SecuSploitX/issues) if you encounter problems
- Join the [Discussions](https://github.com/AUX-441/SecuSploitX/discussions) for community support

---

**Enjoy SecuSploitX in GUI mode — with zero setup headaches! 🐳✨**