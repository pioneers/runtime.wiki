## Introduction

Create an empty unit file (`filename.service`) for each process you want to manage and place it in `/etc/systemd/system`. This file describes how `systemd` should handle each process.
Each unit file is split by sections, which start with `[SectionName]` on some line and have some settings on the lines after. Here is a description for some settings, but the rest can be found at these references.

Settings for the Unit/Install sections of unit files
https://www.freedesktop.org/software/systemd/man/systemd.unit.html

Settings for the Service section of the unit files
https://www.freedesktop.org/software/systemd/man/systemd.service.html

[Unit]

`Description=`The description for the process being managed.

`BindsTo=`A list of unit files for other processes that this process should be bound to. For example, if it's set to "a.service b.service c.service", then when one of the processes managed by a/b/c.service starts/restarts/stops, then the process managed by this unit file will also start/restart/stop. This setting is one-directional, so if the process managed by this unit file starts/restarts/stops, then it won't affect the processes managed by `a/b/c.service`

[Service]

`ExecStart=`Command for starting the process. Only use absolute paths, no relative paths. For executables (which includes the output of compiling c programs), the command is just the absolute path to the executable. If you have something like a python script that isn't executable, the command would be something like "/path/to/python /location/of/python/script.py"

`Restart=`Condition for restarting the process. "on-failure" means any non-zero exit status or unclean signal.

[Install]

`WantedBy=`A list of unit files that "want" this process to start. Basically just set it to "multi-user.target" since it's unlikely this setting will be set to anything else. Effectively, it will cause this process to start on startup.
