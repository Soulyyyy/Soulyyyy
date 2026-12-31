![Toppy the magician, a 3D face scan and a strategy game map](./banner.png)

[![LinkedIn](./linkedin.svg)](https://www.linkedin.com/in/soulaimane-jad-bajilali-470b5022a/) [![Email](./email.svg)](mailto:souly.jad@gmail.com) [![Toppy](./toppy.svg)](https://toppy.app)

## Hey, I’m Soulaimane Jad Bajilali 👋

Most people call me **Souly**. I’m a computer science student at [INSA Lyon](https://www.insa-lyon.fr/en), graduating in 2029. I like working on both sides of a button, from how it feels to click it to what happens on the server when you do.

### Things I’ve built

- **[Toppy](https://github.com/Soulyyyy/Toppy-Showcase)** ([live app](https://toppy.app)) is a Discord bot and web dashboard I built and deployed on my own. My favorite detail is the save bar. Change a role, edit a welcome message, switch the XP system on, and you can still save or discard everything in one click.
- **[3D facial reconstruction / Project BURNOUT](https://github.com/Soulyyyy/3D-Facial-Reconstruction)** was a five-person project to help design custom orthotics. I wrote most of the pipeline. The tricky part was keeping details like the nose and lips sharp when combining 50 views. When a frame aligns poorly, the code looks for a replacement taken from a similar angle.

  <details>
  <summary>How do you tell when a face scan goes wrong?</summary>

  I aligned each view with a nearby one using point-to-plane ICP at three scales. To flag unreliable alignments, I checked the smallest eigenvalue of the information matrix. In one run, the final registration RMSE averaged **0.74 mm across 49 alignments**. That measures how closely corresponding points lined up. We’d need a reference scan to evaluate the accuracy of the reconstructed face itself.

  </details>

- **[Dominion Empire](https://github.com/Soulyyyy/Dominion-Empire)** is a strategy game where up to 40 bots fight over 320,000 tiles. I wrote the game code for our team of three. My favorite trick was shifting a NumPy mask in four directions to find every tile bordering a territory.

### A bit more about me

- I tutor four first-year engineering students in linear algebra and calculus.
- I’ve helped run Starz, a Discord community of 6,000 members.
- I main Kazuya in Tekken 8. Debugging a missed input at 60 FPS is still debugging.
- I speak French, English, Arabic, Spanish, and a little Chinese.

### What I work with

**Languages** · TypeScript, JavaScript, Python, C++, C, SQL  
**Web & infrastructure** · React, Next.js, Node.js, Express, MySQL, Docker, Linux  
**Scientific computing** · NumPy, Open3D, MATLAB

### Say hi

I’m looking for a **three-month software engineering internship starting in mid-June 2027** anywhere in the world. I’m also exploring **apprenticeships in France starting in September 2027**.

[Email me](mailto:souly.jad@gmail.com) or [find me on LinkedIn](https://www.linkedin.com/in/soulaimane-jad-bajilali-470b5022a/).
