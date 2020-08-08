## Introduction

Systemd is a set of tools on Linux used to configure the behavior of processes with regards to when they startup, what happens before/after they startup, what to do when they error, etc. This provides a robust backend for all processes in Runtime by allowing those processes to start in a specific order after the device boots up and handling any errors appropriately.


## Unit Files

Each process is configured by its corresponding unit file. Unit files should be named with the `.service` extension and be placed in the `/etc/systemd/system` directory. Each unit file is split by sections, which start with `[SectionName]` on one line and have settings on the following lines.

Here is a description for some of the settings. Check the links in [Additional Resources](#additional-resources) for more settings.

[Unit]

`Description=`The description for the process being managed.

`BindsTo=`A list of unit files for other processes that this process should be bound to. For example, if it's set to "a.service b.service c.service", then when one of the processes managed by a/b/c.service starts/restarts/stops, then the process managed by this unit file will also start/restart/stop. This setting is one-directional, so if the process managed by this unit file starts/restarts/stops, then it won't affect the processes managed by `a/b/c.service`

[Service]

`ExecStart=`Command for starting the process. Only use absolute paths, no relative paths. For executables (which includes the output of compiling c programs), the command is just the absolute path to the executable. If you have something like a python script that isn't executable, the command would be something like "/path/to/python /location/of/python/script.py"

`Restart=`Condition for restarting the process. "on-failure" means any non-zero exit status or unclean signal.

[Install]

`WantedBy=`A list of unit files that "want" this process to start. Basically just set it to "multi-user.target" since it's unlikely this setting will be set to anything else. Effectively, it will cause this process to start on startup.


## Useful Commands

Here is a list of useful commands you can use when working with systemd.

TODO


## Additional Resources

* [Tutorial on systemd commands](https://www.digitalocean.com/community/tutorials/systemd-essentials-working-with-services-units-and-the-journal)

* [Tutorial on systemd unit files](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)

* [Settings for the Unit/Install sections of unit files](https://www.freedesktop.org/software/systemd/man/systemd.unit.html)

* [Settings for the Service section of the unit files](https://www.freedesktop.org/software/systemd/man/systemd.service.html)

