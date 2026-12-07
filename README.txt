Milestones Group - Milo Chat Widget
===================================

What to upload (keep this layout, next to the page that shows the chat):

  index.html                  Paste its contents into your website (replaces the old chat code).
  milestones_group_logo.png   Logo (chat footer and background).
  milo/                       Milo's 6 pictures:
      body-wave.webp          greeting / resting
      body-thumbsup.webp      normal answer, contact form
      body-amazed.webp        several products, recording a voice message
      body-confused.webp      thinking while the reply is on its way
      body-celebrate.webp     hover on Milo, details received
      body-sad.webp           errors, offline, "not available", "Before you go"

  preview.html                Demo page to try the widget in a browser (NOT needed on the site).

The folder name must stay "milo" (small letters). If the pictures are somewhere else, change
MILO_PATH (must end with "/") and LOGO_URL at the top of the <script> in index.html.
The old face-*.webp files are no longer used and can be deleted.

Where Milo appears
  - The chat button: Milo himself (no circle). Waves now and then, jumps happily on hover.
  - Next to the open chat (screens 900 px wide and more): standing, floating, breathing,
    changing expression with a smooth cross-fade and a small body gesture.
  - On phones the chat is full screen, so Milo appears on the chat button only.

The chatbot may choose Milo's expression by adding "mood" to its JSON reply:
  {"reply": "...", "mood": "celebrate"}   (wave, thumbsup, amazed, confused, celebrate, sad)
Without it the widget picks the expression from the reply text.
