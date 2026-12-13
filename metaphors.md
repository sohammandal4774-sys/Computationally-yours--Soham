# metaphor log

# Computational Metaphors

Five ways to compute the plasma, from the rules in identity.md.

| Metaphor | What it does | Could fail by |
|---|---|---|
| Particle system with temperature and time | Particles carry a velocity. Temperature sets how hard they jostle, and below the threshold they bind. Time is the step count, so a sheet can show the same particles early, midway through cooling, or late. | Looking like a generic physics screensaver |
| Flocking | Each particle steers toward the average of its neighbors. | Reading as birds or fish, and alignment alone never makes anything bind |
| Spring network | Bonds are springs that stretch and snap, and each snap spawns two new particles. | Looking like a ball-and-stick molecule diagram from a textbook |
| Grid of cells | Each cell flips between free and bound as the temperature drops, close to how lattice QCD works. | Faking a sharp switch, when the plasma changes smoothly |
| Cooling field | A temperature field fades over time and particles condense where it drops. | Turning into a heat map with gradients, which breaks the plain-on-purpose look |

## The One Kept And Why

The particle system, with temperature and time as its two parameters. Temperature is the first rule of the identity and decides how the particles behave. Time is the step count that every sheet already prints, and it decides how far along the cooling the sheet is. Together they can hold the other behaviors: flocking becomes the behavior above the threshold, and the spring network becomes the behavior below it. The grid and the cooling field are set aside. The grid pushes toward a sharp switch, and the field invites gradients.

Time and temperature can run in two modes. In the linked mode, a cooling schedule ties temperature to the step count, the way the plasma cooled as time passed. In the independent mode, the viewer sets each one separately and can hold one fixed while varying the other. Every sheet prints which mode it used, along with its temperature, seed, and step count, so it can still be regenerated.


The kept metaphor needs a temperature where behavior changes, and identity.md already flags that the real change is smooth. The choice is between a visible threshold that a viewer can read and a blended crossover that is closer to the physics.
