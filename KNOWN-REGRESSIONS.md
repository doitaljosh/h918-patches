# Known regressions

## USBC05
External display experiment caused boot failure.
Reverted to the working USBC04C baseline.

## IPA07
Initial compilation failure in the QMI response structure.
Corrected in IPA07A.

## IPA07A userspace integration
Startup scripts must recognize the updated IPA07
ARMED and READY log markers.
