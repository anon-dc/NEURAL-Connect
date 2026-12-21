NEURAL Connect Admin - distributable files
No source code here: these are the compiled, ready-to-run files for end users and administrators.
Copies only - the originals stay where the portal itself serves them from, so copying this folder
never affects the running app.

QUICK REFERENCE - which file is which
  NeuralConnectAdminSetup.exe     Portal installer (recommended). Run this on the server machine.
  NeuralConnectAdmin.msi          Portal installer (plain MSI, same product as the .exe above).
  NeuralConnectAgent.exe          Agent program file. Run on a computer you'll support remotely.
  NeuralConnectAgent.msi          Agent installer (MSI) for the same program as the .exe above.
  NeuralConnectAgentStub.exe      Generic agent installer stub - a template, not a real install.
  NeuralConnectAgent-android.apk  Agent for Android - a template, not a real install.
  NeuralConnectHost.exe           Technician's screen-viewing tool. Run on the technician's own PC.

PORTAL (the management server an administrator installs on one machine)
  NeuralConnectAdminSetup.exe  Recommended installer: license activation + setup UI, installs the
                               portal as the "NeuralConnectPortal" Windows service.
  NeuralConnectAdmin.msi       The portal as a plain MSI package (used by the Setup Assistant; choose
                               NeuralConnectAdminSetup.exe instead unless you specifically need the MSI).

AGENT (installed on each computer you'll support remotely)
  NeuralConnectAgent.exe       The agent, run directly or as the payload the stub/MSI install.
  NeuralConnectAgent.msi       The agent packaged as an MSI, for installing with the
                               "NeuralAdminAgent" Windows service.
  NeuralConnectAgentStub.exe   A generic copy of the small installer stub. Real installs should come
                               from the portal's own Build page, which appends that computer's
                               enrollment token to a fresh copy of this stub automatically - this copy
                               has no enrollment token and will not connect to a portal on its own.
  NeuralConnectAgent-android.apk  The Android agent. Like the stub above, a real install should come
                               from the portal's Build page so it carries that build's enrollment token.

TECHNICIAN TOOL (run on a technician's own computer, not the supported machine)
  NeuralConnectHost.exe        The Host Client: the desktop window a technician uses to see and
                               control a connected computer's screen. Also downloadable from the
                               portal's console at any time.

These files are rebuilt from source whenever the project changes; replace this folder's copies after
a rebuild if you keep them for distribution.
