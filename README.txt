
Patch 1.6.1 — Student list + first-name tokens

This patch does three things:
1) Student CSV mapping now supports two header styles:
   A) Name, Email, Year, Gender, Pronouns
   B) id, firstName, lastName, gender, parentName, parentEmail, years
   The picker builds a unified entry and will show the full name while providing the first name to parents emails.

2) Feedback emails now use FIRST NAME in subject/body tokens. The UI field still shows the selected display name.

3) Mobile UX tweaks: template tiles stack vertically; button font-sizes are consistent; header spacing improved.

How to apply:
- Unzip over your existing repo so these files overwrite:
  components/StudentPicker.tsx
  pages/feedback.tsx
  styles/globals.css

No env changes needed.
