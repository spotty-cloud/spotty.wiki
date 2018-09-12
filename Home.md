# Spotty

Spotty helps you to train deep learning models on [AWS Spot Instances](https://aws.amazon.com/ec2/spot/).

You don't need to spend time on:
- manually starting Spot Instances
- installation of NVIDIA drivers
- managing snapshots and AMIs
- detaching remote processes from your SSH sessions

Just start an instance using the following command:
```bash
$ spotty start
```
It will run a Spot Instance, restore snapshots if any, synchronize the project with the instance 
and start Docker container with the environment.

Then train your model:
```bash
$ spotty run train
```
It runs your custom training command inside the Docker container. The remote connection uses 
[tmux](https://github.com/tmux/tmux/wiki), so you can close the connection and come back to the running process any time later.

Connect to the container if necessary:
```bash
$ spotty ssh
```
It uses [tmux](https://github.com/tmux/tmux/wiki) session, so you can always detach the session using
__`Crtl + b`__, then __`d`__ combination of keys and attach that session later using the `spotty ssh` command again.
