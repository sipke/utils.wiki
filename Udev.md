# Re-run rules

udevadm control --reload-rules && udevadm trigger

# List info on device.

 udevadm info -a /dev/<name>