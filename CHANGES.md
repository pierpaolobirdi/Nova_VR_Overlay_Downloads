- **"Buscar actualizaciones" / "Comprobar ahora"**: a small window "Buscando actualizaciones..." opens at once (at
  least 1 s). A newer version: the question to install it, as before. None: no window any more, the footer says
  "Tienes la última versión (Ver. X)" for 10 s; a failed check, "No se pudo comprobar..." in red for 10 s.
- **The same button checks the license now** (as at start and every 6 hours): new engine message `kMsgCheckLicense`;
  the request and its result are written to the log only. With the engine stopped it is checked when it starts.
- **Fix: the first beta was not published**: the public `builds` branch existed without a `BUILD` file and reading it
  stopped `publish_beta.sh`. Now that means "first beta" (and a missing `BUILD` of the private build no longer stops
  it either).
