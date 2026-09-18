# MS7

## 1. Value Proposition
### 1.1 Base value proposition
For young adults and individuals who want to better recognize, understand, and manage their daily emotions, our application provides a centralized, private emotional toolbox that brings together different coping and reflection exercises in one place. Unlike generic mental health apps that force users into rigid meditation routines or unrealistically assume that people already know how to name their exact emotion upfront, our solution adapts directly to the user's immediate mood, context, and energy level.

The app makes emotional check-ins easy and stress-free. Users do not need to find the perfect label right away; they can log how they feel through quick taps, text, or voice notes, write out their thoughts in a private space without feeling judged, or try situational exercises like the Scream Tank, Tear Collection, Custom Interval Breathing, Body Mapping, or the Achievement Jar. Over time, the app turns everyday interactions into clear self-knowledge, helping users notice recurring patterns in their mood, identify what specific situations trigger certain feelings, and discover which regulation tools actually help them regain balance. We supply the user with the tools and information it needs in order to support their mental health.

### 1.2 Context-aware (CAS) features


## 2. UI/UX Design
### Color palette

#### Overview

<img width="100%" alt="ARK color palette: Soft Peach, Princeton Orange, Cinnabar, Coffee Bean, Verdigris" src="https://github.com/user-attachments/assets/990bafae-da9d-4fee-b76e-3e1145f2d9bb" />

ARK uses five colors. They're the same ones we set in [MS6](./MS6), so nothing changed visually. What's new here is the reasoning: why each color makes sense for an app about emotions, how we show a strong feeling without making the screen feel like an alarm, and the contrast check.

| Role | Swatch | Hex | Where we use it |
|---|---|---|---|
| Canvas | <img width="60" height="60" alt="#F9DEAA" src="https://github.com/user-attachments/assets/e4676d1b-5222-4050-8b8f-5607df176991" /> | `#F9DEAA` Soft Peach | Screen background, cards and containers. It's what the user is looking at most of the time. |
| Ink | <img width="60" height="60" alt="#221100" src="https://github.com/user-attachments/assets/b1c0a93b-304a-45ec-8e59-596dbdb10c88" /> | `#221100` Coffee Bean | All text, all icons, outlines and the focus ring. Also the dark background behind the *Memories* icon. |
| Action | <img width="60" height="60" alt="#F8840E" src="https://github.com/user-attachments/assets/7446bc6e-7cf1-4644-ba63-0a62b04a2dd5" /> | `#F8840E` Princeton Orange | The main button on each screen: *Empezar*, *Añadir al frasco*, the active tab. |
| Regulation | <img width="60" height="60" alt="#2BA79B" src="https://github.com/user-attachments/assets/dacb6238-f258-4a1d-9a71-bc5adb7760d7" /> | `#2BA79B` Verdigris | Breathing rings, progress, finished states and secondary navigation. |
| Intensity | <img width="60" height="60" alt="#EB5249" src="https://github.com/user-attachments/assets/d02df475-d490-436b-b5fb-3c2f5e1909e2" /> | `#EB5249` Cinnabar | Small accents only: high-intensity marks, delete confirmations, form errors. Never a full screen. |

We don't have extra colors for success, warning and error. Those are Verdigris, Princeton Orange and Cinnabar, always with an icon and a word next to them. The lighter and darker versions we need for pressed and disabled states come from the Material 3 tonal palettes generated from these same five, which is the design system we chose in [MS6](./MS6).

#### Why these five colors

The obvious answer would be "warm colors excite you and cool colors calm you down". We looked it up and that isn't really what the studies found.

Valdez and Mehrabian (1994) tested hue, saturation and brightness separately and got `arousal = .60 x saturation - .31 x brightness`. Saturation is what moves the needle, and the hue matters much less than designers usually assume. Wilms and Oberfeld (2018) ran the same kind of experiment while measuring heart rate and skin conductance, and also found that saturated colors raise arousal, plus arousal going up as the hue moves from blue and green towards red. The two papers disagree about brightness, so we didn't build anything on that part.

What we took from this: a screen feels calm when only a small part of it is covered in saturated color. It's about how much space a color takes up, not just which color it is. That's why our background is the only washed-out color in the set, and why the bright ones are limited to buttons and small marks.

| Color | Calm or alert | Why we picked it |
|---|---|---|
| Soft Peach `#F9DEAA` | Calm | It's the only low-saturation color we have, which is why it's the one allowed to fill the screen. It's also a warm yellow. In the Manchester Colour Wheel study (Carruthers et al., 2010), yellow was the shade healthy participants picked for a normal mood, while grey was the one anxious and depressed participants picked for theirs. We didn't want a grey app for an app about mood. |
| Coffee Bean `#221100` | Neutral | It's not pure black, it's a very dark warm brown, so the text layer keeps the warmth of the rest of the palette instead of looking clinical. It also gives us the strongest contrast in the whole set. |
| Princeton Orange `#F8840E` | Activating, on purpose | It's our most saturated color, so it pulls the eye to one thing per screen: the button that starts a tool. Its hue is far from red, which is the direction that raises arousal in the Wilms and Oberfeld study, so it invites without feeling like a warning. We use it for what the app is offering, never to describe how the user feels. |
| Verdigris `#2BA79B` | Calming | A blue-green, which is the low-arousal end of the hue axis in both studies. It's the color of the breathing ring, of progress and of finishing something: the parts of the app meant to bring the user down, not up. |
| Cinnabar `#EB5249` | Alert | The closest thing to red we have. It's the only color allowed to mean "look at this now", and that only works if it stays rare, so we keep its area small. |

As a rough guide we aim for about 70% of the screen in Soft Peach, 20% in Coffee Bean (text, icons, outlines) and 10% shared between the other three, with one orange button per screen.

#### Showing strong emotions without alarming the user

The user might open this app while they're angry, panicking or crying, so the screen can't react to that by getting louder. The background stays Soft Peach whether the user logs "calm" or "furious", and a stronger feeling is shown with a bigger mark plus a number and a label, with the color only backing that up. Cinnabar is reserved for the app's own problems, like a form that didn't validate or a "delete this forever" confirmation, and never for an emotion: a hard feeling isn't an error and coloring it like one would tell the user that part of what they feel is broken. It also never fills a background, sits behind a paragraph, or blinks. The button that takes the user into a tool that helps is the orange one, so on a bad moment the most visible thing on screen is something to do, not a warning sign.

#### Accessibility: AA contrast check

We calculated every ratio with the WCAG formula. AA asks for 4.5:1 for normal text, and 3:1 for big text (24px and up) and for icons and borders. Looking at our type sizes in [MS6](./MS6), only H1 counts as big text, so H2, H3 and body text all have to reach 4.5:1. These are the pairs the app is allowed to draw, and they work in both directions:

| Pair | Ratio | AA |
|---|---|---|
| Coffee Bean `#221100` with Soft Peach `#F9DEAA` | 13.98:1 | Passes |
| Coffee Bean `#221100` with Princeton Orange `#F8840E` | 7.23:1 | Passes |
| Coffee Bean `#221100` with Verdigris `#2BA79B` | 6.19:1 | Passes |
| Coffee Bean `#221100` with Cinnabar `#EB5249` | 5.08:1 | Passes, icons and short labels only |

Everything else fails. Orange (1.94:1), teal (2.26:1) and red (2.75:1) as text on the peach background are all far below 4.5:1, so Coffee Bean is the only text color we can use there. White fails too (2.53:1 on orange, 2.96:1 on teal), which is why the app has no white text at all. Since those three fills also stay under the 3:1 a button needs against what's around it, every filled control gets a 1 to 2px Coffee Bean outline, and Coffee Bean is the focus ring as well.

We also ran the palette through a colour blindness simulation (Viénot et al., 1999). Almost everything holds up, but Coffee Bean on Cinnabar drops to 3.75:1 under protanopia and stops passing, which is why that pair is limited to icons and short labels. The simulation also confirms that orange and red look nearly identical to a lot of people, so the intensity scale can't depend on that step alone. That's why the size, the number and the label come first, which is what we already promised in MS6.

### Fonts
### Icons
### Images and illustrations
### Navigational patterns and navigation map
### UI prototype: Views 1 to 12

## Contributions
| Member | MS7 issues | Contribution |
|---|---|---|
| Felipe Gaitán | MS7-02, MS7-07, MS7-23 | |
| Yefran Céspedes | MS7-11, MS7-17, MS7-21 | |
| David Forero | MS7-05, MS7-08, MS7-14 | Color Palette |
| Laura Martínez |  MS7-04, MS7-19, MS7-24 | |
| Laura Avelino | MS7-09, MS7-12, MS7-15 | |
| Gabriel Guevara | MS7-03, MS7-16, MS7-20 | |

## References

- Carruthers, H. R., Morris, J., Tarrier, N., & Whorwell, P. J. (2010). [The Manchester Color Wheel](https://link.springer.com/article/10.1186/1471-2288-10-12). *BMC Medical Research Methodology*, 10, 12.
- Valdez, P., & Mehrabian, A. (1994). [Effects of color on emotions](https://pubmed.ncbi.nlm.nih.gov/7996122/). *Journal of Experimental Psychology: General*, 123(4), 394–409.
- Viénot, F., Brettel, H., & Mollon, J. D. (1999). Digital video colourmaps for checking the legibility of displays by dichromats. *Color Research & Application*, 24(4), 243–252.
- W3C. [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/).
- Wilms, L., & Oberfeld, D. (2018). [Color and emotion: effects of hue, saturation, and brightness](https://doi.org/10.1007/s00426-017-0880-8). *Psychological Research*, 82.