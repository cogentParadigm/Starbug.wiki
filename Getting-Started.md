Getting started is easy. Assuming you have cloned a copy and are now in the project directory, you can follow these steps.

1. If this is the first time you are installing Starbug, copy the sb command to your system:

    `sudo cp sb /usr/bin/`

1. Initialize git submodules:

    `git submodule init`

    `git submodule update`

1. Generate and edit a host configuration:

    `sb generate host`

    Once generated, update etc/db/default.json with your database credentials and etc/Host.php with your relative URL path if you are installing Starbug in a sub-directory.

1. Run setup:

    `sb setup`

1. When you subsequently pull new code into this project directory, run migrate.

    `sb migrate`

The first time you clone any Starbug project to a new environment, you will have to do steps 2-4 to setup your environment.