## Setup

1. Download the source code or clone the git repository to a folder on your computer.
1. Install prerequisites, for example using `apt-get`
  * `sudo apt-get install gtk+2.0`.
  * `sudo apt-get install libmysqlclient-dev` (only required if building the server).
1. Navigate to the `src` folder.
1. Setup dependencies: `./configure`.
  * Add `--enable-server` if building the server.
1. (If you have problems building, `autoreconf --force --install`.)

## Building

1. Navigate to the `src` folder.
1. Build: `make clean && make`.
1. Optionally install the program: `make install`.

## Running the server
[This](../blob/patch/sql/server-schema.sql) is a list of SQL statements needed in order to setup the database.
