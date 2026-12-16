---
title: Jiawei Liu
description: Jiawei (David) Liu, Carnegie Mellon BESA student in Electrical and Computer Engineering and Music Technology working on audio signal processing and generative music tools.
author: Jiawei Liu
canonical: https://davidliu.io/
name: David Liu
native_name: 刘嘉唯
email: jiaweil6@andrew.cmu.edu
cv: files/cv.pdf
portrait:
  light: img/profile-photo-light.jpg
  dark: img/profile-photo.jpg
  alt: Portrait of Jiawei Liu
social:
  - { icon: fab fa-github, label: GitHub, url: "https://github.com/jiaweil6" }
---

## About

Hey, I'm David! I'm an undergrad at Carnegie Mellon University in the BESA program, studying Electrical and Computer Engineering and Music Technology. As a musician, engineer, and researcher, I'm particularly interested in how advanced technology can help people become a more creative version of themselves. My engineering interests center on signal processing, especially signals sampled at 44.1 kHz. Feel free to reach out if you have any questions, or if you just want to chat!

Right now I'm a teaching assistant for Intro to Computer Music with Prof. Chris Donahue, and I'm working on machine learning for music: steering a music diffusion model to write DJ transitions, and fine-tuning Piano Genie to play jazz and J-pop.

I'm also a sports enthusiast. Collegiate-level badminton player 🏸, single-digit handicap golfer ⛳, and recently a V2-4 climber 🧗. I'm always down to stay active, so definitely hit me up if you're interested!

### Interests

- Audio Signal Processing
- Generative Music
- Machine Learning
- Electroacoustics

### Skills

- **Machine Learning** — PyTorch · Diffusion Models · LoRA · Distillation
- **Digital Signal Processing** — Python · MATLAB · C · Max/MSP
- **Software Engineering** — JavaScript · Git · GitHub Actions
- **Music Production** — Logic · Ableton · Pro Tools

### Languages

- **🇺🇸 English** — Native or bilingual proficiency
- **🇨🇳 Chinese** — Native or bilingual proficiency
- **🇰🇷 Korean** — Daily conversational proficiency

## Education

### Carnegie Mellon University

```yaml
logo: img/trajectory/carnegie-mellon-wordmark.png
logo_alt: Carnegie Mellon University wordmark
degree: BESA in ECE and Music Technology
meta: Pittsburgh, PA · Class of 2027 · President, CMU Badminton · Founding Member, CMU Audio Engineering Society.
```

### Dwight School Seoul

```yaml
logo: img/trajectory/dwight-school-shield.png
logo_alt: Dwight School shield
degree: International Baccalaureate Diploma Programme
meta: Seoul, South Korea · Class of 2023 · Varsity Badminton, Varsity Basketball, Varsity Volleyball, Orchestra.
```

## Experience

### Research Intern, Course Development

```yaml
date: May 2026 – Aug 2026
organization: Intro to Computer Music, Carnegie Mellon University
organization_url: https://www.cs.cmu.edu/~15322/
details: Advised by Prof. Chris Donahue
links:
  - { icon: far fa-copy, label: Course site, url: "https://www.cs.cmu.edu/~15322/" }
  - { icon: far fa-arrow-alt-circle-right, label: browseraudio on GitHub, url: "https://github.com/jiaweil6/browseraudio" }
  - { icon: far fa-arrow-alt-circle-right, label: PyPI, url: "https://pypi.org/project/browseraudio/" }
```

Co-developed the course's rebuild from Nyquist to Python, along with its interactive online textbook and course website (Jupyter Book, MyST, GitHub Actions). Built widget libraries for live in-browser Python (Pyodide), Plotly, and Manim that let students hear and see DSP concepts; designed and implemented the convolution, Fourier, and filters assignment end to end, including its Gradescope autograder; and created and published **browseraudio**, an open-source library for recording and playing audio in browser-based Python.

### Teaching Assistant

```yaml
date: Jan 2026 – Dec 2026
organization: Intro to Computer Music, Carnegie Mellon University
organization_url: https://www.cs.cmu.edu/~15322/
details: Taught by Prof. Chris Donahue
links:
  - { icon: far fa-copy, label: Course site, url: "https://www.cs.cmu.edu/~15322/" }
```

TA for both the original Nyquist course and its Python redesign, a programming- and project-based course covering digital audio, sound synthesis, and audio signal processing. Hold office hours and review sessions, answer student questions on Piazza, and grade assignments and final projects.

## Projects

### ThirdDeck

```yaml
date: Nov 2026
url: https://github.com/jiaweil6/ThirdDeck
links:
  - { icon: fab fa-github, label: GitHub, url: "https://github.com/jiaweil6/ThirdDeck" }
  - { icon: far fa-arrow-alt-circle-right, label: Audio demo, url: "https://davidliu.io/ThirdDeck/" }
```

Team project for Generative AI (10-423) at Carnegie Mellon University. Steers Stable Audio 3, an open-weight music diffusion model, to generate the transition between two songs the way a DJ would. Differentiable loudness and key losses steer each denoising step without retraining. The model has no tempo input, so the final method starts it from a crossfade time-stretched onto the tempo ramp and optimizes the noise the sampler draws at every step, which keeps the crossfade's beats and lands the target key far more often. I also fine-tuned a LoRA on transitions from real DJ mixes.

### ICM Interactive Textbook

```yaml
date: May 2026
url: https://www.cs.cmu.edu/~15322/book/index.html
links:
  - { icon: far fa-arrow-alt-circle-right, label: Textbook, url: "https://www.cs.cmu.edu/~15322/book/index.html" }
  - { icon: far fa-copy, label: Course site, url: "https://www.cs.cmu.edu/~15322/" }
```

The online textbook for Intro to Computer Music (15-322/622) at Carnegie Mellon University. I did not write the book's content; I built its widgets, formatting, and design. That includes three widget libraries for sliders, interactive Plotly plots, and Manim animations, used throughout chapters 3 to 8 so students can hear and see each idea; live in-browser Python through Pyodide, so there is nothing to install; and the pipeline that assembles the chapters, converts them to MyST, and publishes the book.

### CMUapartment.com

```yaml
date: Jan 2024
url: https://davidliu.io/cmu-apartment/
links:
  - { icon: far fa-arrow-alt-circle-right, label: Live site, url: "https://davidliu.io/cmu-apartment/" }
  - { icon: fab fa-github, label: GitHub, url: "https://github.com/jiaweil6/cmu-apartment" }
```

24-hour hackathon project, rebuilt in 2026. Led a three-person team to build a website that helps CMU students find housing by ranking apartments on each student's priorities, with a responsive JavaScript, Bootstrap, and jQuery front end. In November 2026 I rebuilt it with AI coding agents as a Next.js site with a map of every apartment, plus GitHub Actions that keep prices, availability, commute times, and the list of buildings up to date on their own. The original cmuapartment.com domain is no longer active, so the site now lives on GitHub Pages.

## Music

### Max Genie

```yaml
date: Apr 2026
url: https://github.com/jiaweil6/max-genie
subtitle: Digital instrument in Max/MSP · Piano Genie style modes
links:
  - { icon: fab fa-github, label: GitHub, url: "https://github.com/jiaweil6/max-genie" }
  - { icon: far fa-arrow-alt-circle-right, label: Mac app, url: "https://github.com/jiaweil6/max-genie/releases/tag/v1.0" }
  - { icon: fab fa-github, label: Style modes code, url: "https://github.com/jiaweil6/piano-genie-styles" }
  - { icon: far fa-arrow-alt-circle-right, label: Web demo, url: "https://davidliu.io/piano-genie-styles/demo/" }
```

Started as my final project for Twisted Signals at Carnegie Mellon University. A Max/MSP instrument built around Piano Genie, so eight computer keys play all 88 piano keys, released as a standalone Mac app that runs offline. A real-time arranger re-voices the notes as classical, jazz, or J-pop through a custom 8-voice sampler. I then fine-tuned Piano Genie's decoder in PyTorch into swappable jazz and J-pop style modes, keeping the encoder frozen so the buttons feel the same in every mode, and curated a J-pop piano dataset from Aria-MIDI with MinHash cover matching. Both modes beat the base model on held-out songs, and a web demo switches between them.

### The Spark in Me

```yaml
date: 2023
url: https://www.youtube.com/watch?v=eSNqY8VBvJM
subtitle: Original song · Dwight School Seoul's official school song
links:
  - { icon: fab fa-youtube, label: Watch on YouTube, url: "https://www.youtube.com/watch?v=eSNqY8VBvJM" }
```

An original song I wrote for my high school's tenth anniversary, which became Dwight School Seoul's official school song. I composed and arranged it in MIDI, brought in string players and drummers to record their parts, mixed it in Ableton Live, and mastered it in Dolby Atmos in Logic Pro. Lyrics and vocals by Sehyun Ra, additional vocals by Emily Bell, and saxophone by James Jang.

### Someone You Loved

```yaml
date: 2023
url: https://www.youtube.com/watch?v=nc-TanIDAzU
subtitle: Orchestral arrangement of the Lewis Capaldi song
links:
  - { icon: fab fa-youtube, label: Watch on YouTube, url: "https://www.youtube.com/watch?v=nc-TanIDAzU" }
```

An orchestral, cinematic arrangement. I arranged it in MIDI, brought in string players and percussionists to record their parts, and mixed the session of more than 50 tracks in Ableton Live before mastering it in stereo.

## Blog

### Algorithm Behind Digital Equalizer? How Is EQ Implemented in a Computer?

```yaml
date: Jan 2026
tag: Filters
url: https://davidaudio.streamlit.app/equalizer
link_label: Read on Streamlit
```

How digital EQ filters (low-pass, high-pass, shelf, band-pass, and notch) shape the volume of each frequency band. The original Streamlit post, not yet translated into a live pyquist notebook.

### Algorithm Behind Finishing a 40-Min Lecture in 20? What Is Phase Vocoder?

```yaml
date: Jun 2025
tag: Phase Vocoder
url: https://davidaudio.streamlit.app/phase_vocoder
link_label: Read on Streamlit
```

How the phase vocoder speeds audio up or slows it down without changing its pitch. The original Streamlit post, not yet translated into a live pyquist notebook.

### Algorithm Behind Realistic Reverb? What is Convolution?

```yaml
date: Mar 2025
tag: Reverb
url: blog/audio/posts/convolution.html
link_label: Read post
```

An interactive version of the original Streamlit post, covering the main intuition, equations, and figures behind convolution reverb.
