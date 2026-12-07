Milestones Group - Milo Chat Widget
===================================
Files:
  index.html                 The chat widget. Paste its contents into your website (same as before).
  milo/                      Milo's pictures: face-*.webp (header, launcher, message avatars)
                             and body-*.webp (welcome card, contact card). Upload the whole folder.
  milestones_group_logo.png  Logo (footer and chat background).
  preview.html               Demo page to preview the widget in a browser (not needed on the site).

Upload the "milo" folder and milestones_group_logo.png next to the page, or change MILO_PATH /
LOGO_URL at the top of the <script> to their full URLs (MILO_PATH must end with "/").

Milo's expressions (chosen automatically):
  wave       greeting, resting, Milo is back after a team member leaves
  confused   Milo is thinking (while the reply is on its way), or did not understand / voice not clear
  thumbsup   normal answer, team member notified
  amazed     a reply with several products / options, the visitor is recording a voice message
  celebrate  contact details received, "great choice", congratulations
  sad        errors, offline, "unfortunately / not available"
The chatbot can choose the face itself by adding "mood" to its JSON reply,
e.g. {"reply": "...", "mood": "celebrate"}. Without it the widget picks from the reply text.
