# ISAAC OS 1.1

1. Unzip. Upload the contents of this folder to a new private GitHub repository.
2. In Vercel, Add New > Project > import repository. Framework preset: Other. Root directory: repository root. Leave build command and output directory unset. Deploy.
3. Open the HTTPS URL in Safari on iPhone, Share > Add to Home Screen (Open as Web App if offered). Android: Chrome > Install app / Add to Home screen.
4. Wait until offline ready appears; reopen in airplane mode to test.

No backend, login, Apple Health sync or cloud backup. Hosting URL is public unless separately protected; the source includes the initial personal profile. Logs remain in localStorage on each browser/origin; export JSON before moving devices or clearing data, then import on the new installation. Keep backups private.

Local test: python -m http.server 8000 from this folder, open http://localhost:8000. Service workers require HTTPS or localhost.
