<img width="1000" height="1040" alt="25493" src="https://github.com/user-attachments/assets/143ee1ff-483d-4a48-ba6b-196c4cf8a51f" />
# Androi
Führe iOS auf deinem Android-Smartphone in einer normalen App aus. Kein Root, kein Emulator. Geschrieben in Rust.
p abgerufen	GPL-2.0 oder höher bzw. LGPL-3.0 oder höher, reims-vgpu und metal2vulkan ; GPL-3.0 (iDroid)
Turnip, der Vulkan-Treiber für Adreno-GPUs	wird beim Erstellen der App abgerufen	MIT, Mesa
PanVK, der Vulkan-Treiber für Mali-GPUs	wird beim Erstellen der App abgerufen	MIT, Mesa , als mali-panvk mit einem Fix von Androi's
Der Loader für Vulkan-Treiber	wird beim Erstellen der App abgerufen	BSD-2-Clause, libadrenotools von Billy Laws
Der Tontreiber, seine Schallplatten und die Lautstärkeregelung	androaudio/, androk/src/audio.rs,rust/src/sound.rs	GPL-3.0, iDroid guest/audio/ , kernel/hostlink.cpp,VolumeLink
Das Netzwerk, das iOS sieht (NECP-Antworten, Schnittstellen- und Routenaufrufe, DNS über Android, die Lease für configd) und die WLAN-Karte für wifid	androk/src/net.rs, config.rs,wifi.rs	GPL-3.0, iDroid kernel/bsd_net.cpp , bsd_if.cpp, wifi.cpp,tools/fwprep/wifi.go
IPA-Import: Was eine App benötigt, um bei iOS registriert zu werden	rust/src/ipa.rs,rust/guest/lsrebuild.c	GPL-3.0, iDroid Installer , IpaPayload,guest/installer/
Die Kamera: das Kamera-Plug-in von iOS, das Aufnahmeprofil, die Linsen des Telefons	androcam/, androk/src/camera.rs, rust/src/camera.rs,phone_camera.rs	GPL-3.0, iDroid guest/camera/ , tools/fwprep/camera.go,CameraLink
Protokolle im ZIP-Format und dessen Inhaltsanbieter teilen (adaptiert von LogShare, LogProvider)	app/src/main/java/com/androi/LogShare.java,LogProvider.java	GPL-3.0, iDroid
Rust-Crates zur Vorbereitung: sha2, hmac, hkdf, aes, ctr, aes-gcm, p256, base64, lzfse_rust, flate2	rust/Cargo.toml	MIT- oder Apache-2.0-Lizenz (jede Bibliothek hat ihre eigene Lizenz)
Untersuchte Projekte:

Projekt	Lizenz	Wird verwendet für
iDroid	GPL-3.0; Name und Bild vorbehalten ( TRADEMARKS.md)	Wie iOS in einer Android-App ausgeführt wird: Kernel-Austausch, Seccomp-Traps, Setup-Ablauf; Geräteprüfung portiert (siehe oben)
Bergamotte	MIT; XNU-Patches APSL 2.0	iPhone XR / iOS 18 Firmware-Layout (die Wiederherstellungs-RAM-Disk ist ein vollständiger Benutzerbereich), cryptexes, AMFI- und dyld-Hinweise, arm64e auf CPUs ohne PAC; LZBITMAP- und pacstrip-Code (siehe oben)
Die Software von Apple ist nicht Teil dieses Repositorys und wird nicht von Apple vertrieben. Die iOS-Firmware stammt von Apple; die App lädt sie von Apple herunter oder verwendet eine von Ihnen bereitgestellte Kopie gemäß Apples Lizenz. iOS, iPhone, iPadOS und Metal sind Marken von Apple Inc. Android ist eine Marke von Google LLC. Androi steht in keiner Verbindung zu Apple oder Google und wird von diesen auch nicht unterstützt.
