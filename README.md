# Tower of Babel

A countertop translator with a push-to-talk key for each person. English on one side, español on the other.

![Concept render of the translator on dark suiting cloth. Two banks of raised keys flank a screen showing “A little shorter?” and “¿Un poco más corto?”](assets/countertop-translator.jpg)

## At Abel’s shop

I went to see my tailor, Abel. His wife speaks only Spanish. When a customer comes in who doesn’t speak it, even a small alteration can be hard to explain. There are translation apps on the phones people carry into the shop. When I was there, nobody pulled one out.

It’s a tiny shop. The lights are bright, there’s nowhere to sit, and a line forms at the counter. I know the family, so I’m comfortable waiting. If it’s your first visit, you’re trying to explain where you want a hem to fall while people wait behind you. Finding an app, picking two languages, and showing a stranger where to tap is one more thing to figure out together.

That got me thinking about the big record key on an old tape recorder. I wanted a translator that could sit on Abel’s counter, ready to use. If someone looked unsure, his wife could show them how to start a conversation just by pointing to a key.

## One turn at the counter

Say a customer wants to ask, **“A little shorter?”** They hold the green key on the English side, speak, then let go. The device sends the phrase over Wi-Fi to a third-party translation service. The screen shows both versions and the speaker plays **“¿Un poco más corto?”** Abel’s wife can answer by holding the green key on the español side. That key tells the device which way to translate.

| Key on either side | What it does |
| --- | --- |
| Green · microphone | Hold to talk. Release to translate. |
| Red · stop square | Stop the current playback. |
| Yellow · replay arrow | Play the last translation again. |

## From sketch to enclosure

<table>
  <tr>
    <td width="64%"><img src="assets/original-prototype.png" alt="Original sketch with a central touchscreen, Wi-Fi indicator, and mirrored control banks on purple and amber rails."></td>
    <td width="36%"><img src="assets/recorder-reference.jpg" alt="Reference photo of a silver QFX cassette recorder with a perforated speaker grille and raised transport keys."></td>
  </tr>
  <tr>
    <td>My first sketch. Each person gets the same three controls.</td>
    <td>The tape recorder that inspired the keys and grille.</td>
  </tr>
</table>

The opening image is an AI concept render. It keeps the sketch’s violet and amber rails and gives the keys enough height to find by touch. Close-ups of sculpted keys and light catching a metal edge in the RAMA WORKS gallery informed the finish. [M6-A gallery](https://rama.works/m6a/) · [Concept render prompt](assets/render-prompt.txt)

### Inside the device

![Exploded hardware diagram. The touchscreen and six keys lift off a board carrying the switches, microphones, speakers and Wi-Fi module. The board sits inside a shallow base with rubber feet.](assets/assembly-study.png)

This is a proposed layout. The embedded computer would handle recording and playback, and use Wi-Fi to reach the translation service. The Blender scene opens in the exploded view at frame 48. Scrub back to frame 1 to see the case closed. [Download the editable 3D study](hardware/translator.blend)

## Would a shop buy one?

- **It advertises itself.** Every conversation gives a customer and a shopkeeper a chance to try it. If it helps them settle something as specific as a hem length, either person has a story to tell a friend, a relative, or the owner of another shop.
- **Price could get in the way.** A small shop that would use this every day might have little room in its budget for another device. The open question is what that shop could comfortably pay, including any ongoing translation costs.
