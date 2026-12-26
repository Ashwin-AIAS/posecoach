---
title: PoseCoach API
emoji: 🏋️
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 8000
pinned: false
short_description: Real-time AI gym form correction backend (YOLO26 + RAG)
---

# PoseCoach

PoseCoach watches you train through a phone or laptop camera, scores your form, counts your reps and tells you which joint to fix. It runs in the browser and installs as a web app.

**[Open the live app](https://ashwintaibu-posecoach.hf.space)** (it runs on free hosting, so the first visit may have to wait for the server to wake up)

<!-- Add a 20 to 60 second screen recording here: one squat set with the skeleton, the score and the rep counter visible. -->

## What it does

- **Form score for 18 exercises.** The app compares your joint angles with ranges from motion-capture recordings and shows a short cue for the joint that is off.
- **Rep counter for 17 exercises.** Plank uses a hold timer instead.
- **Posing mode.** It scores 16 bodybuilding poses across 7 competition divisions.
- **Coach chatbot.** It answers from the app's own knowledge base and streams the answer. You can attach a camera snapshot to a question.
- **Training log.** Workouts, sets, progression, calories and a barcode scanner for food.

## Results

| What | Result | How I measured it |
|---|---|---|
| Pose model on a CPU | 57.2 ms P95 | 50 runs of the ONNX export on a Kaggle Xeon CPU |
| Full round trip in the live app | 269 ms median | 50 frames from a desktop browser to the deployed server |
| Same model inside an iPhone browser | 75 ms per frame, median | 50 frames with WebGPU |
| iPhone output against server output | 1.3 px mean difference | 12 joints on one 384 x 512 frame |
| Rep counter with 25 percent of frames dropped | 99.4 percent | 1,020 synthetic rep sequences |
| Automated tests | 848 backend, 594 frontend | 97 percent line coverage on the scoring code |

### What these numbers do not show

- **Keypoint accuracy is still open.** The 4,400 training frames were labeled by the pretrained YOLO26n-pose model, not by people. On held-out video clips my fine-tuned model reaches 0.913 OKS mAP at 0.50, and the pretrained model reaches 0.923 on the same labels. This measures agreement with the pretrained model, so it does not prove that fine-tuning helped. A hand-labeled test set is my next step.
- **Joint angles** differ from those automatic labels by 12.3 degrees on average. I have not yet compared them with the motion-capture data.
- **The rep counter** has only been scored on synthetic sequences. My earlier peak-based version reached 71 percent on Fit3D motion-capture recordings, which is why I replaced it. The current version still has to run on that data.
- **The reference ranges are 3D and the camera is 2D**, so the score depends on where you put the camera.
- **Two exercises have no motion-capture reference of their own.** Bench press borrows the push-up ranges, and plank uses fixed limits.

## The latency problem

In the lab the model needed 57 ms, but the live app still felt slow. I added timing to every stage to find out why.

| Stage (median) | Time |
|---|---|
| JPEG encoding in the browser | 2.5 ms |
| Decoding and inference on the server | 58.5 ms |
| Network | 210.4 ms |
| **Round trip** | **269.1 ms** |

The model was never the problem. About 80 percent of the time went into the network.

I had already spent two rounds on making the model faster before I measured the whole path. Both failed, and neither would have fixed the delay:

- **Int8 quantization** of the full network pushed every detection score to zero.
- **Smaller inputs** (320, 448 and 512 px) moved the keypoints too far. I had set the limit at 0.97 OKS against the 640 px output, and they reached 0.86, 0.91 and 0.93.

The timing also ruled out a larger server, which would only have worked on 58 of the 269 ms.

So I ran the same ONNX file in the browser with WebGPU. An iPhone needs 75 ms per frame, 3.6 times faster than the round trip.

This is still an experiment behind a diagnostics switch, not the default. The first load takes about 41 seconds, and I have not tested heat throttling or Android. The full write-up is in [the latency investigation](thesis_results/01_latency_lab_vs_deployed.md), and the raw measurements are in [`data/eval`](data/eval).

## How it works

```mermaid
flowchart LR
    CAM["Browser camera"] -->|"JPEG over<br/>WebSocket"| ORT["Pose model<br/>(ONNX, CPU)"]
    ORT --> ANG["Smoothing and<br/>joint angles"]
    ANG --> FS["Form score<br/>and cues"]
    ANG --> RC["Rep counter"]
    FS --> UI["Browser overlay"]
    RC --> UI
```

The chatbot runs next to this loop. It looks up passages in ChromaDB, sends text questions to Gemini and questions about a picture to Qwen, and streams the answer back.

Decisions that took the most thought:

- **ONNX Runtime without the Ultralytics wrapper.** The wrapper returned no keypoints after the first frame, so [`onnx_session.py`](app/inference/onnx_session.py) runs the model and decodes the output itself.
- **One frame in flight.** The client sends the next frame only after the last answer arrives, so a slow connection lowers the frame rate instead of building a queue.
- **A rep counter that survives a front view.** When you squat facing the camera, the 2D knee angle barely changes. [`rep_counter.py`](app/analysis/rep_counter.py) also follows how far the hips drop.
- **"I cannot see you" is not a zero.** When too few joints are visible, the scorer reports low confidence instead of a bad score.

**Stack:** Python 3.11, FastAPI, ONNX Runtime, PostgreSQL, Redis, ChromaDB, React 18, TypeScript, Tailwind CSS, Docker, Prometheus and Grafana.

## Model training

1. I took frames at 2 FPS from a public workout video dataset and labeled them with the pretrained YOLO26n-pose.
2. I split training and validation by video clip. Neighboring frames look almost the same, so a random split would have leaked them into both sets.
3. I fine-tuned in two stages: 20 epochs with the backbone frozen, then 30 epochs on all layers at a lower learning rate.
4. I exported the model to ONNX at 640 px.

The scoring ranges come from a separate source: percentiles of joint angles over 8 subjects in the Fit3D motion-capture dataset, stored in [`angle_ranges.json`](app/analysis/angle_ranges.json).

## Run it locally

You need Docker, Git LFS for the model weights, and a Gemini API key for the chatbot.

```bash
git lfs install
git clone https://github.com/Ashwin-AIAS/posecoach.git
cd posecoach
cp .env.example .env      # then add your GEMINI_API_KEY
docker compose up --build
```

The app opens at http://localhost:5173 and the API docs at http://localhost:8000/docs.

Run the tests with Python 3.11 and Node 20:

```bash
pip install -r requirements.txt -r requirements-dev.txt
pytest

cd frontend
npm ci
npm test
```

## Where to look in the code

| Path | What is in it |
|---|---|
| [`app/inference`](app/inference) | Frame decoding, ONNX inference, keypoint smoothing |
| [`app/analysis`](app/analysis) | Joint angles, form scoring, rep counter, posing mode |
| [`app/api/v1/ws_inference.py`](app/api/v1/ws_inference.py) | The WebSocket that ties the live loop together |
| [`app/chatbot`](app/chatbot) | Retrieval, model routing, streaming |
| [`frontend/src`](frontend/src) | The React app |
| [`scripts`](scripts) | Evaluation scripts behind the results above |

## Privacy

The server processes camera frames in memory and never writes them to disk. If you sign in, it saves keypoints and scores with your session, and you can delete your account and data. A snapshot goes to an external model (Qwen, through OpenRouter) only when you attach one to a chat question.

## Data and credits

- Workout videos: [Workout/Fitness Video dataset](https://www.kaggle.com/datasets/hasyimabdillah/workoutfitness-video) by Hasyim Abdillah on Kaggle
- Motion capture: [Fit3D](https://fit3d.imar.ro/)
- Pose model: YOLO26 by [Ultralytics](https://github.com/ultralytics/ultralytics), licensed under AGPL-3.0
- Food data: [Open Food Facts](https://world.openfoodfacts.org/)

I built PoseCoach with Claude Code. The agent setup, rules and commands are described in [docs/CLAUDE_CODE_SETUP.md](docs/CLAUDE_CODE_SETUP.md).

Ashwin Vignesh M, [LinkedIn](https://linkedin.com/in/ashwin-aias), [GitHub](https://github.com/Ashwin-AIAS)
