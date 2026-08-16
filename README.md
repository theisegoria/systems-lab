# Systems Lab

A native macOS Modelica workspace — browse the standard library, draw and read
schematics, simulate, and plot. Free, offline, and Apple Silicon native.

**[Download the latest release →](https://github.com/theisegoria/systems-lab/releases/latest)**

Requires macOS 26 or later on Apple Silicon.

> **First launch needs one extra step.** This build is signed with a Developer
> ID but is **not yet notarized by Apple**, so macOS will say it "cannot be
> opened because Apple cannot check it for malicious software". See
> [Installing](#installing) below — it takes about ten seconds, and notarization
> is coming in a subsequent release.

---

## What it does

- **Browses the whole Modelica Standard Library 4.1.0** — all 6,749 classes, as
  a real package hierarchy, with icons rendered from the library's own graphical
  annotations rather than from shipped images.
- **Draws schematics** from any model's placement and connection annotations.
  The geometry matches the library's own routing on 99% of 16,273 connections.
- **Simulates** through a bundled Rumoca engine, streaming the compiler's phases
  as it goes, and classifying a failure by the stage it happened in rather than
  dumping a wall of text.
- **Plots** with min/max decimation, so a single-sample spike survives being
  zoomed out, and phase-plane plots for attractors.
- **Analyses structure** — equations, unknowns, solution order, and which
  variables are undetermined. This works even on models that will not simulate,
  which is often exactly when you need it.
- **Exports** FMUs and 27 other code-generation targets.

Everything runs locally. The app makes no network requests.

## What it does not do yet

This is version 0.2, and it is honest about its edges:

- **Parameters are edited as text.** There is no inspector yet, so changing a
  resistance means typing it in the source editor.
- **Diagram editing is move-only.** You can drag a component and the change is
  written back as a minimal edit to your `.mo` file, with proper undo. You
  cannot yet add, connect, or delete components from the canvas.
- **Simulation settings come from the model.** Stop time and tolerance are read
  from the model's `experiment` annotation; there is no settings sheet to
  override them, and the solver is always the engine's default.
- **Runs are not saved.** Results are lost when you quit.
- **Plot axes have no units** yet.

## About engine coverage

Roughly **28% of the standard library's 566 root examples simulate end to end**
with the bundled engine. That is a property of Rumoca's current maturity, not of
your model, and the app is built to say so rather than to look broken:

- Classes carry a coverage badge. A **filled** badge means the engine was
  actually run on that model and this is measured evidence; an **outlined** badge
  is a published estimate for its package.
- A failure names the stage it happened in — parsing, flattening, lowering,
  initialization, or integration — and says plainly when the limitation is the
  engine's rather than your model's.
- The distinction between "this checked out statically" and "this actually
  simulated" is kept explicit throughout.

Electrical, Blocks, Rotational and Thermal are solid. Fluid, MultiBody and
StateGraph largely are not, yet. This improves as the engine does.

## Installing

1. Download the `.dmg` from the [latest release](https://github.com/theisegoria/systems-lab/releases/latest).
2. Open it and drag **Systems Lab** to Applications.
3. Double-click it. macOS will refuse and say it cannot check the app for
   malicious software.
4. Open **System Settings → Privacy & Security**, scroll to the bottom, and
   click **Open Anyway** next to the message about Systems Lab.
5. Confirm. It opens normally from then on.

### Why that step exists

The app is signed with a Developer ID certificate — you can verify that
yourself:

```sh
codesign -dv --verbose=2 "/Applications/Systems Lab.app"
# Authority=Developer ID Application: Benjamin Haire (Q73Q75XA2B)
# flags=0x10000(runtime)
```

What it is missing is Apple's **notarization**, a separate step where Apple
scans the binary and issues a ticket. Without that ticket, Gatekeeper blocks a
downloaded app by default. It is on the list for the next release. Until then
the prompt is expected, and the signature above is what tells you the build
actually came from me and has not been altered since.

## Companion iOS app

`SystemsLab-iOS-<version>-unsigned.ipa` in the release is an iPhone and iPad
companion. It browses the whole standard library, renders schematics with the
same code the Mac uses, shows highlighted source, and opens `.mo` files from
Files or iCloud Drive.

**It does not simulate.** iOS does not permit an app to run a separate process,
and the Modelica engine is a command-line program, so running models on a phone
needs the engine rebuilt as a library or a link to a Mac. The app says so
plainly rather than offering a Simulate button that cannot work.

### Installing it

The `.ipa` is **deliberately unsigned**, so you sign it yourself with your own
Apple ID. That way it costs you nothing and costs me none of a 100-device
provisioning limit.

1. Enable **Settings → Privacy & Security → Developer Mode** on the device.
2. Sign and install the `.ipa` with [Sideloadly](https://sideloadly.io),
   [AltStore](https://altstore.io), or Xcode's Devices window.
3. Trust the developer profile under **Settings → General → VPN & Device
   Management**.

With a free Apple ID the signature expires after **seven days** and the app has
to be re-signed. A paid Apple Developer account extends that to a year. That is
Apple's rule, not a limitation of the app.

## Licences

Systems Lab is Apache-2.0. It redistributes, unmodified:

| Component | Licence |
|---|---|
| [Rumoca](https://github.com/CogniPilot/rumoca) compiler and language server | Apache-2.0 |
| [Modelica Standard Library](https://github.com/modelica/ModelicaStandardLibrary) 4.1.0 | BSD-3-Clause |
| [Modelica Language Specification](https://github.com/modelica/ModelicaSpecification) 3.7 | CC-BY-SA-4.0 |

Full notices ship inside the app at
`Systems Lab.app/Contents/Resources/ThirdPartyNotices`.

Modelica is a registered trademark of the Modelica Association. This project is
not affiliated with or endorsed by the Modelica Association or the Rumoca
authors.

## Reporting a problem

Open an [issue](https://github.com/theisegoria/systems-lab/issues). If a model
fails to simulate, the failure card in the app has a **Command** disclosure with
the exact engine invocation — including that makes a report far easier to act
on.
