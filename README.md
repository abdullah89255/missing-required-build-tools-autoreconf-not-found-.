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

```bash
conda install -c conda-forge libpostal
```

Then download data manually into `~/libpostal_data` and set `POSTAL_DATA_DIR`.

---

Let me know if you want a **Docker** version or **automated install script**. You're 5 minutes from a working recon!
