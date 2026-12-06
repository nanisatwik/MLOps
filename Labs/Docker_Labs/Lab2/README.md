# Docker Lab 2 - My Changes

## What this lab does
This lab trains a small model that predicts the type of Iris flower, then runs a web page where you can enter flower measurements and get a prediction. Everything runs inside Docker.

There are two ways to run it:
- **dockerfile**: builds one image that trains the model and runs the web app.
- **docker-compose.yml**: runs two containers, one that trains the model and one that serves it.

## Problems I found in the original lab
1. **The app couldn't be opened.** The Python app ran on port 4000, but Docker was set up for port 80. Because they didn't match, the web page never loaded. I made them all use the same port (8080).
2. **Debug mode was left on.** Flask's debug mode includes a tool that can run code on the server. That should never be on inside a container, so I turned it off by default.
3. **Errors looked like success.** If you sent bad input, the app returned an error message but still said "200 OK". It now returns "400 Bad Request", so it's clear the request failed.

## What I changed and why
- **Smaller base image:** The serving part now uses `python:3.10-slim` instead of the full Python image. Less unnecessary software, smaller image.
- **No pip cache:** Added `--no-cache-dir` so downloaded install files don't stay inside the image.
- **Faster rebuilds:** The requirements are copied before the code, so changing the code doesn't reinstall TensorFlow every time.
- **Not running as admin:** The app runs as a normal user (`appuser`) instead of root. Safer if something goes wrong.
- **Health check:** Added a `/health` page. Docker checks it every 30 seconds to make sure the app is actually working.
- **Removed an unsafe flag:** Removed `--trusted-host`, an old setting that skipped security checks during installs.
- **Fixed versions:** Pinned `keras==2.15.0` so it always matches the TensorFlow version.
- **.dockerignore:** Stops unneeded files (cache files, local models) from being copied into the image.
- **Compose file:** Kept the original two-container setup, fixed the port, made the source files read-only inside containers, and added a health check and auto-restart.

## Result
| Image | Size |
|---|---|
| Original | 4.15 GB |
| After my changes | 2.09 GB (about 50% smaller) |

Most of the remaining size is TensorFlow itself. Because dependencies are installed before the code is copied, rebuilding without changing requirements skips the TensorFlow install entirely.

## How to run it

**Step 1: Build the image.**
```bash
docker build -t lab-modified .
```

**Step 2: Start the container.**
```bash
docker run -d -p 8081:8080 --name lab-test lab-modified
```
I used port 8081 on my computer because 8080 was already being used by another project.

**Step 3: Check that it's healthy.**
```bash
curl localhost:8081/health
docker ps
```
You should see `{"status":"ok"}`, and the container should say **(healthy)**.

![Container is healthy](screenshots/healthy.png)

**Step 4: Make a prediction.**
Open `http://localhost:8081/predict` in your browser, enter the flower measurements, and submit.

![Prediction result](screenshots/prediction.png)

**Step 5: Confirm it's not running as root.**
```bash
docker exec lab-test whoami
```
This prints `appuser`, which shows the app runs as a normal user.

![Running as appuser](screenshots/whoami.png)

**Step 6: Test bad input.**
```bash
curl -i -X POST localhost:8081/predict -d "sepal_length=abc"
```
The first line shows `400 BAD REQUEST`.

**Step 7: Stop it.**
```bash
docker rm -f lab-test
```

**Or run with Docker Compose instead:**
```bash
docker compose up
```
Then open `http://localhost:8081/predict`. This way is slower to start (a few minutes) because each container installs TensorFlow when it starts.