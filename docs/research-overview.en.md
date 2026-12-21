# Digital Perception · 数字感知

Digital Senses for World Models

[简体中文](research-overview.md) · [Back to the project](../README.en.md)

## Project vision

How can a model learn about the physical world through its senses and its own actions? Digital Perception explores this question by recording video, sound, touch, and force from the same event as digital data. We want the model to learn how these signals relate to one another and predict what will change when it acts.

## How experience shapes intuition

An experienced mechanic may narrow down the cause of a fault just by listening to an engine. Years of experience help the mechanic recognize patterns in tone, rhythm, and vibration. The mechanic may find it hard to explain exactly which cues led to that judgment. This kind of practical knowledge is often called *tacit knowledge*.

Imagine an infant exploring an object by looking at it, touching it, and pushing it. This illustrates what we mean by **preverbal sensorimotor intuition**. Could a model draw directly on sensory experience to make judgments and anticipate the consequences of an action before it can describe them in words? We hypothesize that repeated cycles of observation, action, and feedback can help a model develop this ability. We plan to test that hypothesis with repeatable prediction experiments.

## How the model learns

1. **Record and align the signals.** Record each action and its timing. Synchronize video, audio, and contact measurements from the same event. Keep timestamps, sensor locations, measurement ranges, and physical units so that readings can be interpreted and compared.
2. **Update the internal state.** The model combines its previous state, new observations, and the actions it has taken to update its representation of object positions, contact, and changes in the environment. Each sensory stream can use continuous features or discrete tokens. The task determines which information the encoding must preserve. For example, predicting contact force requires both timing and amplitude information.
3. **Predict what an action will do.** Given its current state and a proposed action, the model predicts what it will see, hear, and feel next. Once the action takes place, the measured signals serve as training targets. The prediction errors guide updates to the model.
4. **Connect perception to language.** Language lets people give instructions and lets the model describe predictions and explain judgments. The model can perform core perception tasks directly on sensory representations and share physical observations and predictions with a language model.

We will start with vision, hearing, touch, and contact force. Later work could use inertial and position sensors to track body movement and chemical sensors to measure signals associated with smell and taste.

## First experiment

**How accurately can a model estimate contact force from the video and sound of a single tap?**

- Tap objects made of different materials. Record synchronized video, audio, and force measurements. Log the object, action, and sensor conditions for each trial.
- Use the same training and test sets to compare video alone, audio alone, and video with audio. For a simple baseline, always predict the median peak contact force in the training set. Compare predictions with the force sensor measurements.
- Split the data by object. Keep all taps on the same object in a single set. Report the mean absolute error in peak contact force in newtons, both overall and for each material.

This experiment tests whether the model can use multiple signals to estimate a property of an event it has already observed. The next stage will test **prediction before contact**. Give the model observations from before the tap and the parameters of the planned action, such as tapping speed. Ask it to predict the sound and force at contact. Vary the action across repeated trials on the same object and check the predictions against the measurements.

## Related research

- **ROMA** combines vision, audio, touch, and force sensing with active exploration. The model can choose to press or shake an object to gather more evidence. [ROMA paper](https://arxiv.org/abs/2610.06955)
- **DreamTacVLA** uses a tactile world model to predict the tactile feedback a proposed action would produce. It then uses that prediction to refine the action. [DreamTacVLA paper](https://arxiv.org/abs/2512.23864)
- **Uni-Perceiver** encodes text, image patches, and video segments as separate token sequences and processes them with a shared Transformer. [Uni-Perceiver paper](https://arxiv.org/abs/2112.01522)

The project is at the research design stage. The proposed model and experiments await validation.
