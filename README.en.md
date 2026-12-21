# Digital Perception · 数字感知

From digital perception to the formation of values in agents

[简体中文](README.md) · [Research manifesto](docs/research-manifesto.en.md) · [Research overview](docs/research-overview.en.md)

**If an agent can predict the consequences of an action, how does it decide which consequences matter most?** Digital Perception is an open-source research project. We ask whether a digital agent with a world model can develop relatively stable priorities through long-term interaction and how those priorities might shape what it notices and explores next.

Open research note on this branch · [Can shared experiences give rise to affective bonds in an agent?](docs/affective-bonds.en.md)

## Starting with perception

Our first goal is to turn the signals humans sense into digital data. These data can help world models learn how those signals relate to actions, objects, and changes in the environment.

Language models learn from language. Digital Perception explores how world models can also learn from direct observations such as contact, sound, and motion. When you lift a cup, a camera can record how the cup moves, tactile sensors can record contact at the fingertips, and a force sensor can record how the grip changes. Aligning these observations gives a model a way to learn how the same action changes the signals across senses.

## Sensing modalities

- **Vision and hearing** cover images, motion, sound, and their changes over time.
- **Touch and force sensing** cover pressure, vibration, and temperature at the skin, as well as contact force and resistance.
- **Smell and taste** use sensor readings of chemicals associated with odors and flavors.
- **Proprioception and balance** cover body position, movement, and orientation.

The work starts with capturing and synchronizing signals, representing them as data, and predicting across senses. Measurable tasks include identifying a contact event and using video and sound to predict the force produced by contact.

## First experiment

Record video, audio, and contact force while tapping different materials. Align the three signals in time. On held-out recordings, compare how well a model predicts contact force from video alone, audio alone, and both together.

The project is at the concept stage. The first experiment is planned.

## License

[MIT](LICENSE)
