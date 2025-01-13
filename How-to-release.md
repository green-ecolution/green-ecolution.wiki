1. **Backend release anstoßen.** Releasebranch erstellen (`release/v<version>`) und PR von release Branch zu main erstellen. Pipeline startet automatisch stage build.
2. **Frontend release anstoßen.** Releasebranch erstellen (`release/v<version>`) und PR von release Branch zu main erstellen. Pipeline startet automatisch stage build.
3. Testen
4. Zuerst Backend in main mergen. Release Tag wird automatisch erstellt und Pipeline deployed zu prod umgebung.
5. Dann Frontend in main mergen. Release Tag wird automatisch erstellt und Pipeline deployed zu prod umgebung.