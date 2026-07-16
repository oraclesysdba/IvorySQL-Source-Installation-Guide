# IvorySQL Source Installation Guide

This guide describes how to install IvorySQL from source on RHEL, CentOS, or Oracle Linux 9, including all required system packages, configuration parameters, and compilation steps.

---

## 1. Required System Packages (Dependencies)

Before compiling IvorySQL, you must install the GCC compiler, build tools, and development headers for libraries used by IvorySQL features (such as XML and UUID support).

Run the following command as a user with `sudo` privileges to install all required dependencies:

```bash
sudo dnf install -y \
    gcc \
    make \
    bison \
    flex \
    readline-devel \
    zlib-devel \
    openssl-devel \
    libxml2-devel \
    libuuid-devel \
    libicu-devel
```

### Why these packages are needed:
* **`gcc`, `make`**: The compiler and build engine to compile C source code.
* **`bison`, `flex`**: Parser and lexer generators required to build the SQL query parser.
* **`readline-devel`**: Allows command history and line editing in the `psql` command-line tool.
* **`zlib-devel`**: Used for data compression.
* **`openssl-devel`**: Provides secure SSL/TLS communication capabilities.
* **`libxml2-devel`**: Required for XML support (`--with-libxml`).
* **`libuuid-devel`**: Required for E2FS UUID generation (`--with-uuid=e2fs`) used by `contrib/uuid-ossp`.
* **`libicu-devel`**: Required for ICU Unicode collation and localization support.

---

## 2. Compilation and Installation Steps

With all system dependencies installed, perform the following steps in the IvorySQL source directory (e.g., `/tmp/IvorySQL-master`):

### Step 2.1: Configure the Source Tree
Run the `configure` script to check the system environment and generate the Makefiles. Specify the target installation directory using `--prefix`.

```bash
./configure \
    --prefix=/u03/app/IvorySQL/18 \
    --enable-debug \
    --enable-cassert \
    --with-uuid=e2fs \
    --with-libxml
```

### Step 2.2: Compile the Core Codebase
Compile the code using parallel compilation threads to speed up the process (e.g., matching the number of CPU cores, which is `8` on this system):

```bash
make -j8
```

### Step 2.3: Install the Core Binaries
Install the compiled binaries, libraries, and headers into the target directory `/u03/app/IvorySQL/18`:

```bash
make install
```
*(Note: If the target directory `/u03/app/IvorySQL/18` is owned by `root`, prepending `sudo` is required. If owned by the `ivorysql` user, it is not required).*

### Step 2.4: Compile & Install Contrib Modules (Extensions)
Navigate into the `contrib` directory and compile/install the extra extensions:

```bash
cd contrib
make -j8
make install
```

---

## 3. Post-Installation Setup

After installing the software, you should initialize a database cluster to start using IvorySQL.

### Step 3.1: Configure Environment Variables
Add the IvorySQL binary path to your environment (you can add this to your `~/.bash_profile` or `~/.bashrc`):

```bash
export PATH=/u03/app/IvorySQL/18/bin:$PATH
export LD_LIBRARY_PATH=/u03/app/IvorySQL/18/lib:$LD_LIBRARY_PATH
```

Apply the changes:
```bash
source ~/.bashrc
```

### Step 3.2: Initialize the Database Cluster
Create a new database cluster directory (e.g., at `/u03/app/IvorySQL/18/data`):

```bash
initdb -D /u03/app/IvorySQL/18/data
```

### Step 3.3: Start the Database Server
Start the database server process:

```bash
pg_ctl -D /u03/app/IvorySQL/18/data -l logfile start
```

### Step 3.4: Connect to IvorySQL
Connect to the default database using the `psql` command-line utility:

```bash
psql -d postgres
```
