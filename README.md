# missing-required-build-tools-autoreconf-not-found-.


Also, you're using **zsh** on **Kali Linux**, and the command `./configure` failed because it hasn't been generated yet — `./bootstrap.sh` needs `autoreconf` (from `autoconf`) to create it.

---

### Step-by-Step Fix (Kali Linux)

Run these **one by one** in your `libpostal` directory:

```bash
# 1. Update system and install build dependencies
sudo apt update
sudo apt install -y build-essential autoconf automake libtool pkg-config \
    libsnappy-dev curl wget git
```

> `autoreconf: not found` → fixed by installing `autoconf`

---

```bash
# 2. You're already in ~/Desktop/libpostal — good!
cd ~/Desktop/libpostal
```

---

```bash
# 3. Run bootstrap (this generates ./configure)
./bootstrap.sh
```

> This should now succeed.  
> If you get `permission denied`, run: `chmod +x bootstrap.sh`

---

```bash
# 4. Create data directory (needs ~3GB free)
sudo mkdir -p /opt/libpostal_data
sudo chown $USER:$USER /opt/libpostal_data
```

---

```bash
# 5. Configure with custom data directory
./configure --datadir=/opt/libpostal_data
```

> This creates the `Makefile`

---

```bash
# 6. Compile (use all CPU cores)
make -j$(nproc)
```

> Takes 5–15 minutes depending on your CPU

---

```bash
# 7. Install library
sudo make install
```

---

```bash
# 8. Update linker cache
sudo ldconfig
```

---

```bash
# 9. Download libpostal data (~2.8 GB)
cd /opt/libpostal_data
wget https://libpostal.s3.amazonaws.com/libpostal_data.tar.gz
tar -xzf libpostal_data.tar.gz
```

> Verify: `ls` → should show folders like `transliterate`, `language_classifier`, etc.

---

```bash
# 10. Set environment variable (add to shell)
echo 'export POSTAL_DATA_DIR=/opt/libpostal_data' >> ~/.zshrc
source ~/.zshrc
```

> Or if using `bash`: `echo 'export POSTAL_DATA_DIR=/opt/libpostal_data' >> ~/.bashrc && source ~/.bashrc`

---

### Test It

```bash
# Test address parser
address_parser
```

Type: `123 Main St, San Francisco, CA` → should parse correctly, **no errors**.

Or in Python:
```bash
python3 -c "from postal.parser import parse_address; print(parse_address('Tokyo, Japan'))"
```

---

### Now Run Your Recon Script

```bash
cd /path/to/your/script
./recon-and-fuzz.sh consensus.com
```

The `ERR Error loading transliteration module` should be **gone**.

---

### Common Issues & Fixes

| Issue | Fix |
|------|-----|
| `make: *** No targets specified` | You skipped `./configure` |
| `autoreconf not found` | `sudo apt install autoconf` |
| `permission denied` on `/opt` | Use `~/libpostal_data` instead: `--datadir=$HOME/libpostal_data` |
| Out of disk space | Free up 3+ GB |
| Still fails in script | Add `export POSTAL_DATA_DIR=/opt/libpostal_data` at top of `recon-and-fuzz.sh` |

---

### Alternative: Use Conda (Easier)

If you don’t want to compile:
Great — you're in `/opt/libpostal_data` and the **data files are there** (you extracted them), but the **C library is installed**, yet **no CLI tool** (`address_parser`) and **no Python bindings** (`postal`) were found.

This is **normal** if you only ran `make install` from `libpostal` — it installs the **shared library** (`libpostal.so`) but **does not** install:
- The `address_parser` binary
- Python bindings (`postal` or `pypostal`)

---

## Goal
Fix both:
1. `address_parser: command not found`
2. `ModuleNotFoundError: No module named 'postal'`

---

## Step-by-Step Fix (Kali Linux)

### 1. Install `address_parser` CLI Tool

The `address_parser` binary is **inside the `src/` directory** after building — it was **not installed globally**.

```bash
# Go back to libpostal source
cd ~/Desktop/libpostal/src

# Copy the binary to a directory in your PATH
sudo cp address_parser /usr/local/bin/
sudo cp address_parser_test /usr/local/bin/  # optional
```

Now test:
```bash
address_parser
```
Type: `Tokyo, Japan` → should output:
```
[('tokyo', 'city'), ('japan', 'country')]
```

**Success!**

---

### 2. Install Python Bindings (`postal`)

You need `pypostal` (Python wrapper for libpostal).

```bash
pip3 install postal
```

> If `pip3` not found: `sudo apt install python3-pip`

If you get build errors (common on Kali), install build deps first:
```bash
sudo apt install -y python3-dev libpostal-dev
```

Then:
```bash
pip3 install --no-cache-dir postal
```

---

### 3. Test Python Again

```bash
python3 -c "from postal.parser import parse_address; print(parse_address('Tokyo, Japan'))"
```

**Expected Output**:
```python
[('tokyo', 'city'), ('japan', 'country')]
```

**Success!**

---

### 4. Verify Environment Variable

Make sure `POSTAL_DATA_DIR` is set:
```bash
echo $POSTAL_DATA_DIR
# Should output: /opt/libpostal_data
```

If empty:
```bash
export POSTAL_DATA_DIR=/opt/libpostal_data
```

Add permanently to `~/.zshrc`:
```bash
echo 'export POSTAL_DATA_DIR=/opt/libpostal_data' >> ~/.zshrc
```

---

## Final Test: Run Your Recon Script

```bash
cd /path/to/recon-and-fuzz.sh
./recon-and-fuzz.sh consensus.com
```

**No more libpostal errors!**

---

## Optional: Full Clean Reinstall (Nuclear Option)

If still issues, wipe and redo:

```bash
# Remove old
sudo rm -rf /opt/libpostal_data
sudo rm -rf /usr/local/lib/libpostal*
sudo rm -f /usr/local/bin/address_parser

# Rebuild
cd ~/Desktop/libpostal
git clean -fdx
./bootstrap.sh
./configure --datadir=/opt/libpostal_data
make -j$(nproc)
sudo make install
sudo ldconfig

# Redownload data
sudo mkdir -p /opt/libpostal_data && sudo chown $USER: /opt/libpostal_data
cd /opt/libpostal_data
wget -O libpostal_data.tar.gz https://libpostal.s3.amazonaws.com/libpostal_data.tar.gz
tar -xzf libpostal_data.tar.gz

# Reinstall Python
pip3 uninstall postal -y
pip3 install postal

# Copy CLI
sudo cp ~/Desktop/libpostal/src/address_parser /usr/local/bin/
```

---

## Summary: What You Needed

| Component | Command |
|--------|---------|
| Build deps | `sudo apt install build-essential autoconf python3-dev libsnappy-dev` |
| Compile | `./bootstrap.sh && ./configure --datadir=/opt/libpostal_data && make && sudo make install` |
| Data | `wget + tar` into `/opt/libpostal_data` |
| CLI | `sudo cp src/address_parser /usr/local/bin/` |
| Python | `pip3 install postal` |
| Env | `export POSTAL_DATA_DIR=/opt/libpostal_data` |

---

You're **100% ready**. Run your recon script — it will now pass the libpostal check.

Let me know if you want:
- A **one-click install script**
- Docker version
- Fix for **Amass**, **Sublist3r**, or **ReconFTW** specifically

Happy hacking!
```bash
conda install -c conda-forge libpostal
```

Then download data manually into `~/libpostal_data` and set `POSTAL_DATA_DIR`.

---

