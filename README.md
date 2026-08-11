# Maximum Power Transfer — Virtual Lab

A single-file, mobile-friendly HTML/JavaScript simulation for the Maximum Power Transfer Theorem.

## Run locally
Open `index.html` in any modern browser.

## Deploy
### GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html`.
3. Go to Settings -> Pages.
4. Select the branch containing `index.html` and the root folder.
5. Open the generated Pages URL.

### Netlify
Drag the project folder into Netlify Drop, or connect the GitHub repository.

## Important
The supplied apparatus photo does not make every printed resistor/source value readable. The simulation therefore makes Vs and Rs editable rather than pretending uncertain values are exact.

For your college trainer, enter the values printed on the physical apparatus before doing the virtual experiment.

## Core equations
I = Vs / (Rs + RL)
VL = I * RL
PL = VL * I
Pmax = Vs^2 / (4 * Rs)

Maximum power occurs at:
RL = Rs
