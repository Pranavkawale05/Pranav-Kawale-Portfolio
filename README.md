# Pranav Kawale — portfolio, version 3.4

A static, responsive site. No npm or build step. The three runtime files are index.html, style.css, script.js. projects.json is an optional editorial inventory for future changes; the HTML is the live content, so edit it directly when adding projects.

## Preview
1. Extract this ZIP and open the Pranav-Kawale-Portfolio folder in VS Code. It contains the complete website source; no previous project folder is required.
2. Optionally place your real photograph at `images/profile.jpg` and your latest, public-safe resume at `resume.pdf` (same folder as index.html). A missing photo is hidden; a missing PDF leaves a working email request link.
3. From that folder run `python3 -m http.server 8000`, then open `http://localhost:8000/`.
4. Review every description, skill and certification. Confirm exact public links; not all projects have public URLs. No fake links or fabricated screenshots are included. IncidentIQ public demo is recorded evidence, SolarGuard is stored-data research replay. The project archive includes a mix of academic, concept and application work, not 11 deployed products.
5. Update any changed profile/contact URLs. Consider adding real project screenshots and case studies later. Keep private documents, credentials and private project data out of your repo.

## Deploy
Check your repo and branch with `git status`, `git remote -v`, `git branch --show-current`. After reviewing the site, stage only the intended files: `git add index.html style.css script.js projects.json README.md`. If publishing the photo/resume, add them explicitly. `git commit -m "Refresh recruiter-focused portfolio"`; `git push origin main` (replace main with the actual deployment branch). If the repo is linked to Vercel, check the deployment dashboard; otherwise use your existing GitHub Pages setup. Verify the public URL before adding it to your resume.

Design references: brittanychiang.com (clear project archive), leerob.com (natural bio and typography), yibrahim.com (AI project evidence). Original implementation and layout, not copied templates.

## Certification notes

The Deloitte / Forage and NVIDIA certificate titles were checked against the supplied Drive files. Their original links are retained; verify public access before deployment. Other certificate entries display names and issuers only.
