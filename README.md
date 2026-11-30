import subprocess
import time
import requests


class AppiumServerManager:

    def __init__(self):
        self.appium_process = None

    def start_appium_server(self, port=4723):
        if self.appium_process is not None:
            if self.appium_process.poll() is None:
                print("Appium server already started")
                return

        self.appium_process = subprocess.Popen(
            f"appium --address 127.0.0.1 --port {port}",
            shell=True
        )

        url = f"http://127.0.0.1:{port}/status"

        for _ in range(30):
            if self.appium_process.poll() is not None:
                raise RuntimeError("Appium process stopped unexpectedly")

            try:
                response = requests.get(url, timeout=1)

                if response.status_code == 200:
                    if response.json()["value"]["ready"]:
                        print(f"Appium server started on port {port}")
                        return

            except requests.RequestException:
                pass

            time.sleep(1)

        self.stop_appium_server()
        raise RuntimeError("Appium server failed to start")

    def stop_appium_server(self):
        if self.appium_process is not None:
            if self.appium_process.poll() is None:
                subprocess.run(
                    [
                        "taskkill",
                        "/PID",
                        str(self.appium_process.pid),
                        "/T",
                        "/F"
                    ],
                    check=True
                )

                print("Appium server stopped")

            self.appium_process = None
        else:
            print("No Appium server to stop")