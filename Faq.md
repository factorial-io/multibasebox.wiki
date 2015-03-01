* Fatal error: Host key for XXXXX.dev did not match pre existing key! Server's key was changed recently, or possible man in the middle attack.

Problem: When trying to do fab config:mbb install (first time use) following error occurs. Fatal error: Host key for XXXXX.dev did not match pre-existing key! Server's key was changed recently, or possible man-in-the-middle attack.

Solution: open your ~/.ssh/known_hosts and remove the entry for XXXXX.dev