---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

<style>
.page__content h2, .archive h2 { font-size: 1.45em; margin-top: 2em; padding-top: 0.9em; border-top: 2px solid var(--global-border-color, #d5d9de); }
.research-fig { display: block; margin: 1em auto 1.4em; text-align: center; }
.research-fig img { width: 100%; height: auto; }
.research-fig figcaption { font-size: 0.8em; margin-top: 0.4em; }
</style>

I build and test speech processing systems for people with hearing loss, across embedded hardware, cloud platforms, and machine learning, and I keep real listeners in the loop. I work in the Cochlear Implant Lab at UT Dallas's Center for Robust Speech Systems.

Voice Conversion for Cochlear Implant Users
------
**The question.** Cochlear implants deliver only a coarse version of speech, so understanding a new voice, especially in noise, is hard. Listeners generally understand voices they know better than voices they don't. Can that familiarity advantage be engineered, so that an unfamiliar talker becomes easier to understand?

**The approach.** I tested this in two stages, with 7 cochlear implant users and 10 normal-hearing listeners. First, listeners heard sentences from 12 well-known public figures and 2 unknown talkers, in quiet and in noise, to measure how much a familiar voice helps on its own. Second, I trained a deep-learning voice conversion model (StarGANv2-VC) to re-voice standard test sentences in those 12 familiar voices, then measured how many words cochlear implant users understood. To prepare the training data, I built a speaker-verification pipeline (ECAPA-TDNN embeddings) that keeps only clean, single-speaker audio for each voice.

<figure class="research-fig" style="max-width:500px;">
<a href="/images/slt2026-pipeline.jpg"><img src="/images/slt2026-pipeline.jpg" alt="Three-stage pipeline. Stage 1, generative voice conversion: source speech and a familiar speaker's voice feed acoustic and style embeddings, then a StarGANv2-VC generator. Stage 2, clinical cochlear implant interface: a clinical audio processor turns the sound into electric stimulation. Stage 3, listener evaluation: speech perception testing gives a percent word recognition score."></a>
<figcaption><strong>Figure 1. From voice conversion to listener testing.</strong> VC: voice conversion. CI: cochlear implant. Figure from H. Younis and J. H. L. Hansen, IEEE SLT 2026.</figcaption>
</figure>

**What we found.** Familiar voices held up better than unknown ones for cochlear implant users, especially in noise. Voice conversion depended on the voice: it raised word recognition for 5 of the 12, by up to 8 percentage points, and lowered it for the other 7.

**Why it matters.** The gains trended with each voice's own acoustic traits, such as its pitch range and higher resonances. Common software measures of speech quality (STOI and log-spectral distance) didn't predict them well: of the 6 voices those measures favored, 4 became harder to understand. For hearing technology, converted speech has to be tested with the people who will listen to it.

**Status.** [Presented as a poster](/files/2026-slt-poster.pdf) at the IEEE Spoken Language Technology Workshop (SLT 2026) in Palermo, Italy, December 2026. Earlier stages were presented at the Conference on Implantable Auditory Prostheses (CIAP 2025) and [UT Dallas's ECE Research Day](/files/2026-ece-research-day-poster.pdf). I'm now studying how far an unfamiliar voice should be moved toward a familiar one.

CCi-CLOUD: Remote Listening Tests
------
**The question.** Most cochlear implant listening studies require people to travel to a lab, which limits who can take part and how often. Can these experiments run reliably from wherever the participant is?

**The approach.** As part of the NIH-funded CCi-MOBILE project, I built CCi-CLOUD, which runs listening experiments on Amazon Web Services. A participant connects to a secure virtual desktop from their own location, so everyone uses the same software and sounds. Implant users listen through their own processors or CCi-MOBILE, our lab's research processor. I compared remote results with conventional sound-booth testing over 52 sessions with 20 normal-hearing listeners and 6 cochlear implant users, on three tasks: understanding sentences, recognizing familiar speakers and identifying everyday sounds.

<figure class="research-fig" style="max-width:560px;">
<a href="/images/cci-cloud-remote-testing.jpg"><img src="/images/cci-cloud-remote-testing.jpg" alt="Remote listener testing with CCi-CLOUD. A virtual desktop on AWS WorkSpaces sends test sounds to participants and saves their responses. Remote settings are untreated rooms with no supervision: home, a campus lounge or an office. Normal-hearing listeners use their own computer with headphones or computer speakers. Cochlear implant listeners use a study laptop and an external loudspeaker about 1.5 meters away, and listen through their speech processor."></a>
<figcaption><strong>Figure 2. How a remote listening test works.</strong> NH: normal hearing. CI: cochlear implant. Figure from the submitted CCi-CLOUD manuscript. Created with Figure Labs (AI-assisted).</figcaption>
</figure>

**What we found.** For normal-hearing listeners, every significant difference between test conditions in the sound booth also appeared in the remote sessions. Overall scores still shifted, mainly lower for speech in background noise, so remote and booth scores are comparable but not interchangeable.

**Status.** Presented at CIAP 2023; journal manuscript submitted to *Cochlear Implants International*.

Voice Command Recognition on a Raspberry Pi
------
**The question.** How well can voice commands be recognized in real time on a small, low-power device, and what does it cost in accuracy?

**The approach.** On a Texas Instruments–sponsored project, I trained standard and depthwise-separable convolutional networks (CNN and DS-CNN) on the Google Speech Commands dataset and deployed them on a Raspberry Pi with a four-microphone array, using TensorFlow Lite with on-device feature extraction. Across five commands, the models reached 92.9% to 98.8% test accuracy. Converting one model for the device shrank it from 181 KB to 70 KB, and each 1-second window of audio was processed in under half a second.

<figure class="research-fig" style="max-width:560px;">
<a href="/images/wfiot-pipeline.png"><img src="/images/wfiot-pipeline.png" alt="Real-time command recognition pipeline: continuous raw audio is split into 1-second buffers, MFCC features are extracted, an on-device inference engine scores the command, and if the probability is at least 0.5 an LED is activated; otherwise nothing happens."></a>
<figcaption><strong>Figure 3. How the Raspberry Pi recognizes a command.</strong> From H. Younis and J. H. L. Hansen, IEEE WF-IoT 2021. © 2021 IEEE.</figcaption>
</figure>

**Status.** Published at IEEE WF-IoT 2021. [Code on GitHub](https://github.com/Hazem-AF-Younis/wfiot2021-embedded-command-recognition).

Methods and Tools
------
* **Speech and audio ML:** PyTorch, voice conversion (StarGANv2-VC), speaker verification (ECAPA-TDNN), self-supervised speech models (HuBERT, WavLM), TensorFlow Lite
* **Listener studies:** blinded listening tests, word-level scoring, vocoded simulations of cochlear implant hearing, mixed-effects and ANOVA analysis
* **Objective evaluation:** STOI, log-spectral distance, mel-cepstral distortion, F0 analysis, Praat
* **Systems:** AWS cloud platforms, Raspberry Pi and embedded deployment, MATLAB, Python

Undergraduate Research Mentoring
------
I design research projects that undergraduates can own from the first week.

**The question.** Remote listening tests often open with instruction videos, and fast narrators are hard for older cochlear implant users to follow. Many of these listeners rely on lip reading, so slowing only the audio isn't enough: the voice stays natural, but the lips stop matching the sound. Can instructional speech be slowed down while staying lip-readable?

**How I set it up.** I designed this as a semester project for a sophomore undergraduate researcher and built it so she could start fast. I wrote a proposal with a semester roadmap, and chose open tools and data: the GRID audiovisual corpus, librosa, FFmpeg and the Wav2Lip lip-sync model. I picked these after finding that the original starter code lacked pretrained models. I also built a ready-to-run notebook, so her first experiment needed no setup, and a rating workbook with defined scales, automatic summaries and guided questions to structure her analysis. Each check-in has a written agenda beforehand and a one-page summary afterward.

**The approach.** The student slows short talking-face clips in three ways and compares them: audio only; audio and video slowed evenly; and evenly slowed video with the lips redrawn by Wav2Lip to match the slowed audio. She ran the full pipeline end to end on her own, ahead of our next meeting.

**What we learned.** The first trial produced a useful negative result. With an even slowdown, plainly slowed video already stays in sync, so the lip-sync model has nothing to fix, and it made the mouth noticeably blurrier, a real cost for lip reading. That points the project toward uneven slowdown, which is how people actually speak slowly: pauses and vowels stretch more than consonants. There, plain video can't keep up with the audio, and a model that redraws the lips from the audio should matter.

**Status.** In progress. After the first trial, the student joined the lab in November 2026. The next phase tests uneven slowdown, where pauses stretch more than words, and the project now connects to the lab's broader research on speaker traits such as speech rate. A small listener pilot with vocoded (cochlear implant–simulated) speech is planned for spring.

Earlier, I mentored a senior design team that built a mobile app for crowdsourcing audio data.

My engineering design and course projects are on the [Projects](/projects/) page.
