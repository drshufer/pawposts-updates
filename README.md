# PawPosts updates

Signed PawPosts installers for clinic hubs. Each clinic's hub reads `latest.json` here and follows its own setting
(Options › Updates & PCs: Automatic 2–4 am, Ask a person, or Off).

- Every release and the beta-clinic list are signed with PawPosts' private key; hubs refuse anything else.
- Installers are split into parts under 20 MB.
- Published with `tools/build/make-update.mjs` from the PawPosts repository. Nothing here contains clinic or patient data.
