## Unreleased

* `transformationController` is now wired up instead of being ignored. It
  drives the zoom/pan transform for the mirrored variant, and for the linear
  variant when `enableScale` is true.
* `onMatchTap` now also fires with a custom `matchBuilder`. Tap handlers inside
  a custom card still take priority.
* Simplified the separator height calculation (same output).
* Documented that `BracketMatch.metadata` is not part of equality.

## 1.0.2

* Fixed repository URLs for pub.dev verification.

## 1.0.1

* Documentation cleanup in `README.md` and `CHANGELOG.md`.

## 1.0.0

* Added `BracketVariant.mirrored` - a two-sided bracket where the left half
  progresses left-to-right, the right half progresses right-to-left, and the
  final sits in the center.

## 0.1.0

* Initial release.
