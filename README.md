Deutsch 🇩🇪

Was ist das?

Ein benutzerfreundliches Werkzeug, um System-Informationen (inxi) mit einem Klick zu sammeln, sauber zu formatieren und direkt in die Zwischenablage sowie als Datei auf dem Schreibtisch zu speichern. Ideal für Hilfe-Suchen in Linux-Foren.
Was passiert im Hintergrund?

Wenn du dieses AppImage startest, führt das enthaltene Skript folgende Schritte aus:

    Abhängigkeits-Check: Es prüft, ob wichtige Tools wie inxi, xclip, zenity und python3 installiert sind.

    Automatische Installation: Fehlen diese Programme, erkennt das Skript deinen Paketmanager (APT, DNF, Pacman oder Zypper) und bietet eine automatische Installation an (inklusive libfuse2 für AppImage-Kompatibilität).

    Daten-Sammlung: Es führt inxi -Fzxi -c 0 aus. Der Schalter -c 0 sorgt dafür, dass keine störenden Farbcodes (Steuerzeichen) in der Textdatei landen.

    Wayland-Zyklen Fix: Speziell für moderne Systeme wie Ubuntu 24.04 nutzt das Tool ein Python-GTK-Backend, um sicherzustellen, dass die Zwischenablage auch nach dem Schließen des Programms erhalten bleibt.

    Doppelte Sicherung: Die Infos werden in die Zwischenablage kopiert und als System_Info_Forum.txt auf deinem Schreibtisch gespeichert.

    Voraussetzungen

    Ein Linux-System mit einer grafischen Oberfläche.

    Internetverbindung (nur falls inxi oder zenity nachinstalliert werden müssen).



English 🇺🇸

What is it?

A user-friendly tool designed to gather system information (inxi) with a single click. It formats the data cleanly and saves it to both your clipboard and a text file on your desktop. Perfect for sharing system specs in support forums.
What happens inside the AppImage?

When you run this AppImage, the internal script performs the following actions:

    Dependency Check: It verifies if essential tools like inxi, xclip, zenity, and python3 are present.

    Auto-Installation: If tools are missing, the script identifies your package manager (APT, DNF, Pacman, or Zypper) and offers to install them (including libfuse2 for AppImage support).

    Data Collection: It runs inxi -Fzxi -c 0. The -c 0 flag ensures that no messy ANSI color codes (control characters) end up in your forum post.

    Wayland Clipboard Fix: Especially for modern systems like Ubuntu 24.04, the tool uses a Python-GTK backend to ensure the clipboard content persists even after the app is closed.

    Dual Storage: Information is copied to the clipboard and saved as System_Info_Forum.txt on your desktop.

Requirements

    A Linux distribution with a Desktop Environment.

    Internet connection (only required if missing tools like inxi need to be installed).
