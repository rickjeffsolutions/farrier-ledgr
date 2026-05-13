# CHANGELOG

All notable changes to FarrierLedge will be noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-04-29

- Fixed a stupid regression where the shoeing interval calculator was rounding 6-week cycles down to 5 in certain timezones — several users caught this before I did, sorry about that (#1337)
- Vet record sync no longer drops pathology notes that contain special characters (apparently a lot of vets use slashes in their navicular annotations)
- Minor fixes

---

## [2.4.0] - 2026-03-11

- Route optimization now accounts for gate access windows and farm operating hours, not just GPS distance — should cut down on the "I drove 40 minutes and the barn was locked" situations (#892)
- Invoice templates got a full overhaul: customizable header, your logo, proper line items for materials vs. labor, and the PDF output no longer looks like it came from 2009
- Added per-horse remedial shoeing flags that surface automatically on the appointment screen when vet records indicate navicular, laminitis, or white line disease (#441)
- Trim history graph is back, I accidentally broke it in 2.3.2 and nobody told me for two months

---

## [2.3.0] - 2025-11-04

- Appointment scheduling now supports recurring blocks — set a standing 8-week rotation for a client's whole barn and it just handles it, including bumping conflicts
- Performance improvements
- Fixed the one-tap invoice button sometimes requiring two taps (#809)

---

## [2.2.3] - 2025-08-19

- Equine vet record sync now supports the updated EquiConnect API that rolled out in July — if you were seeing blank records since the update, this fixes it (#731)
- Addressed some memory issues on older Android devices when loading horses with large photo histories
- Minor fixes