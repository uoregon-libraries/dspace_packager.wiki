It is possible to run the packager from a python shell (here using CHC as an example):
- insert some breakpoints
- restart the service, exec into the web container, run python3
- import packager
- packager.process_everything("chc", "fall2026.csv", "config", "files", "tab")

