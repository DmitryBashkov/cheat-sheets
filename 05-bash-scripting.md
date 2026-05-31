# Shell Scripting & Bash

A practical reference for writing reliable Bash scripts — from basics to one-liners.

---

## 1. Shebang and Script Basics

```bash
#!/usr/bin/env bash          # Preferred: finds bash in PATH
#!/bin/bash                  # Absolute path alternative
```

```bash
# Create and run a script
echo '#!/usr/bin/env bash' > script.sh
echo 'echo "Hello, World!"' >> script.sh
chmod +x script.sh           # Make executable
./script.sh                  # Run from current directory

bash script.sh               # Run without chmod (explicit interpreter)
bash -x script.sh            # Debug mode: print each command before executing
bash -n script.sh            # Syntax check only (no execution)
```

**Script header best practices:**

```bash
#!/usr/bin/env bash
set -euo pipefail            # Fail fast, catch unset vars, catch pipe errors
IFS=$'\n\t'                  # Safer word splitting (exclude space)
```

---

## 2. Variables

```bash
# Assignment — NO spaces around =
name="Alice"
count=42
path="/usr/local/bin"

# Access
echo "$name"                 # Always quote variable references
echo "${name}"               # Explicit form (required when adjacent to text)
echo "Hello, ${name}!"

# Default values
echo "${var:-default}"       # Use "default" if var is unset or empty
echo "${var:=default}"       # Assign and use "default" if var is unset or empty
echo "${var:?Error msg}"     # Exit with error if var is unset or empty
echo "${var:+other}"         # Use "other" only if var IS set and non-empty

# Read-only
readonly PI=3.14159

# Unset a variable
unset name

# Integers
declare -i num=10
num+=5                       # Arithmetic assignment (num is now 15)
```

**Quoting rules:**

| Form | Behavior |
|------|----------|
| `"$var"` | Expands variable, preserves whitespace |
| `'$var'` | Literal string, no expansion |
| `${var}` | Explicit boundary for variable name |
| `"${var}"` | Best practice: both quoting and explicit boundary |

---

## 3. Special Variables

| Variable | Meaning |
|----------|---------|
| `$0` | Script name / path |
| `$1` … `$9` | Positional arguments |
| `${10}` | 10th argument (braces required for 2+ digits) |
| `$#` | Number of arguments |
| `$@` | All arguments as separate words (quote-safe) |
| `$*` | All arguments as a single word |
| `$?` | Exit code of the last command |
| `$$` | PID of the current shell |
| `$!` | PID of the last background process |
| `$_` | Last argument of the previous command |
| `$BASH_SOURCE` | Path to the current script file |
| `$LINENO` | Current line number in the script |

```bash
#!/usr/bin/env bash
echo "Script: $0"
echo "First arg: $1"
echo "All args: $@"
echo "Arg count: $#"

# Iterate all args safely
for arg in "$@"; do
    echo "  -> $arg"
done

# Check exit code
ls /nonexistent 2>/dev/null
echo "Exit code: $?"          # Prints: Exit code: 2

# Background PID
sleep 10 &
echo "Background PID: $!"
```

---

## 4. Conditionals

### if / elif / else

```bash
if [[ "$1" == "hello" ]]; then
    echo "Greeting received"
elif [[ "$1" == "bye" ]]; then
    echo "Farewell"
else
    echo "Unknown input"
fi
```

### test / `[ ]` vs `[[ ]]`

| Feature | `[ ]` (test) | `[[ ]]` (bash keyword) |
|---------|-------------|----------------------|
| Pattern matching | No | Yes (`==` with globs) |
| Regex matching | No | Yes (`=~`) |
| `&&` / `||` inside | No (use `-a`/`-o`) | Yes |
| Word splitting risk | Yes (quote everything) | No |
| POSIX portable | Yes | No (bash-specific) |

```bash
# File tests
[[ -f "$file" ]]    # Exists and is a regular file
[[ -d "$dir" ]]     # Exists and is a directory
[[ -e "$path" ]]    # Exists (any type)
[[ -r "$file" ]]    # Readable
[[ -w "$file" ]]    # Writable
[[ -x "$file" ]]    # Executable
[[ -s "$file" ]]    # Exists and is non-empty

# String tests
[[ -z "$str" ]]     # String is empty
[[ -n "$str" ]]     # String is non-empty
[[ "$a" == "$b" ]]  # String equality
[[ "$a" != "$b" ]]  # String inequality
[[ "$a" < "$b" ]]   # Lexicographic less-than (inside [[]])
[[ "$str" =~ ^[0-9]+$ ]]  # Regex match

# Numeric comparisons (use -eq etc. or (( )) for integers)
[[ "$a" -eq "$b" ]] # Equal
[[ "$a" -ne "$b" ]] # Not equal
[[ "$a" -lt "$b" ]] # Less than
[[ "$a" -le "$b" ]] # Less than or equal
[[ "$a" -gt "$b" ]] # Greater than
[[ "$a" -ge "$b" ]] # Greater than or equal

# Arithmetic form (cleaner for integers)
if (( a > b )); then
    echo "$a is greater"
fi

# Combining conditions
if [[ -f "$file" && -r "$file" ]]; then
    echo "File exists and is readable"
fi
```

### case statement

```bash
case "$1" in
    start)   echo "Starting..." ;;
    stop)    echo "Stopping..." ;;
    restart) echo "Restarting..." ;;
    *)       echo "Usage: $0 {start|stop|restart}" ; exit 1 ;;
esac
```

---

## 5. Loops

### for loop

```bash
# Over a list
for color in red green blue; do
    echo "$color"
done

# C-style numeric loop
for (( i=0; i<5; i++ )); do
    echo "i=$i"
done

# Range with brace expansion
for i in {1..10}; do echo "$i"; done
for i in {0..20..5}; do echo "$i"; done   # Step of 5

# Loop over files (glob)
for file in /etc/*.conf; do
    echo "Config: $file"
done

# Loop over files safely (handles spaces in filenames)
while IFS= read -r -d '' file; do
    echo "File: $file"
done < <(find /path -name "*.log" -print0)
```

### while loop

```bash
count=0
while (( count < 5 )); do
    echo "count=$count"
    (( count++ ))
done

# Read until condition
while [[ "$input" != "quit" ]]; do
    read -rp "Enter command (quit to exit): " input
    echo "You entered: $input"
done
```

### until loop

```bash
# Runs until condition becomes true
until ping -c1 example.com &>/dev/null; do
    echo "Waiting for network..."
    sleep 2
done
echo "Network is up"
```

### Loop over lines in a file

```bash
# Safe method — preserves leading whitespace
while IFS= read -r line; do
    echo "Line: $line"
done < /etc/hosts

# Also handles files without a trailing newline
while IFS= read -r line || [[ -n "$line" ]]; do
    echo "$line"
done < file.txt
```

### Loop control

```bash
for i in {1..10}; do
    [[ "$i" -eq 5 ]] && continue   # Skip 5
    [[ "$i" -eq 8 ]] && break      # Stop at 8
    echo "$i"
done
```

---

## 6. Functions

### Define and call

```bash
greet() {
    local name="$1"            # local: scoped to this function
    echo "Hello, ${name}!"
}

greet "Alice"                  # Call: Hello, Alice!
```

### Return values

```bash
# Bash functions return an exit code (0–255), not a value
# Use command substitution to capture output
get_square() {
    local n="$1"
    echo $(( n * n ))          # "Return" via stdout
}

result=$(get_square 7)
echo "7 squared = $result"     # 7 squared = 49

# Exit code as status
is_even() {
    (( $1 % 2 == 0 ))          # Returns 0 (true) if even, 1 (false) if odd
}

if is_even 4; then echo "even"; fi
```

### Local variables and scope

```bash
x="global"

demo() {
    local x="local"
    echo "Inside: $x"           # Inside: local
}

demo
echo "Outside: $x"              # Outside: global
```

### Functions with default args

```bash
create_backup() {
    local src="${1:?Source path required}"
    local dest="${2:-/tmp/backup}"
    cp -r "$src" "$dest"
    echo "Backed up $src to $dest"
}
```

### Returning from nested calls

```bash
cleanup() {
    echo "Cleaning up..."
    rm -f /tmp/myapp_*.tmp
}
trap cleanup EXIT              # Run cleanup() on any exit
```

---

## 7. String Operations

```bash
str="Hello, World!"

# Length
echo "${#str}"                 # 13

# Substring: ${var:offset:length}
echo "${str:7:5}"              # World

# Remove prefix (shortest match)
echo "${str#Hello, }"          # World!

# Remove prefix (longest match)
path="/usr/local/bin/bash"
echo "${path##*/}"             # bash  (basename equivalent)

# Remove suffix (shortest match)
echo "${str%!}"                # Hello, World

# Remove suffix (longest match)
echo "${path%/*}"              # /usr/local/bin  (dirname equivalent)

# Replace first match
echo "${str/World/Bash}"       # Hello, Bash!

# Replace all matches
msg="aabbcc"
echo "${msg//b/X}"             # aaXXcc

# Uppercase / Lowercase (Bash 4+)
echo "${str^^}"                # HELLO, WORLD!
echo "${str,,}"                # hello, world!
echo "${str^}"                 # Hello, World!  (capitalize first)

# Trim leading/trailing whitespace (no built-in; use parameter expansion)
trim() {
    local s="$1"
    s="${s#"${s%%[![:space:]]*}"}"   # trim leading
    s="${s%"${s##*[![:space:]]}"}"   # trim trailing
    echo "$s"
}

# Split a string by delimiter
IFS=',' read -ra parts <<< "one,two,three"
for part in "${parts[@]}"; do
    echo "$part"
done

# Check if string contains substring
if [[ "$str" == *"World"* ]]; then
    echo "Found!"
fi
```

---

## 8. File Operations in Scripts

```bash
# Check existence before operating
file="/etc/passwd"

[[ -f "$file" ]] && echo "Regular file exists"
[[ -d "/etc" ]] && echo "Directory exists"
[[ -e "$file" ]] || { echo "File not found"; exit 1; }

# Create nested directories safely (no error if exists)
mkdir -p /tmp/myapp/logs/2024

# Read file line by line
while IFS= read -r line; do
    echo "Processing: $line"
done < "$file"

# Write to a file
echo "log entry" >> /tmp/myapp/app.log     # Append
echo "fresh start" > /tmp/myapp/app.log    # Overwrite

# Heredoc write
cat > /tmp/config.ini <<'EOF'
[settings]
debug=true
timeout=30
EOF

# Find files and loop over them
while IFS= read -r -d '' f; do
    echo "Found: $f"
    # process "$f"
done < <(find /var/log -name "*.log" -newer /tmp/marker -print0)

# Copy with error handling
cp -r "$src" "$dst" || { echo "Copy failed"; exit 1; }

# Atomic write (write to temp, then move)
tmpfile=$(mktemp)
generate_content > "$tmpfile"
mv "$tmpfile" /etc/myapp/config.cfg

# Cleanup temp files on exit
tmpfile=$(mktemp)
trap 'rm -f "$tmpfile"' EXIT
```

---

## 9. Process & Command Handling

### Command substitution

```bash
now=$(date +%Y-%m-%d)          # Capture output of a command
files=$(ls /etc/*.conf)
count=$(wc -l < /etc/passwd)

# Nesting
echo "Bash version: $(basename "$(which bash)")"
```

### Pipes

```bash
# Pipe stdout of one command to stdin of next
cat /etc/passwd | grep "bash" | awk -F: '{print $1}'

# Avoid useless cat — feed file directly
grep "bash" /etc/passwd | awk -F: '{print $1}'

# Pipe stderr too
command 2>&1 | grep "error"

# Capture piped output
result=$(some_command | grep pattern)
```

### Exit codes

```bash
command
echo $?                        # 0 = success, non-zero = failure

# Conditional on exit code
if grep -q "root" /etc/passwd; then
    echo "root user found"
fi

# Short-circuit operators
mkdir -p /tmp/dir && echo "Created" || echo "Failed"

# Explicit exit
exit 0     # Success
exit 1     # Generic error
exit 2     # Misuse of command
```

### set options for robust scripts

```bash
set -e          # Exit immediately on error
set -u          # Treat unset variables as errors
set -o pipefail # Pipe fails if ANY command in pipe fails
set -x          # Print commands as they execute (debug)

# Combine at top of script
set -euo pipefail

# Disable temporarily for a command that may fail
set +e
risky_command
set -e

# Or use || true to suppress exit on specific failures
risky_command || true
```

### Running commands in background

```bash
long_job &                     # Run in background
pid=$!                         # Capture its PID
echo "Running as PID $pid"
wait "$pid"                    # Wait for it to finish
echo "Exit code: $?"

# Run multiple jobs in parallel
for item in a b c; do
    process "$item" &
done
wait                           # Wait for ALL background jobs
```

### Redirections

```bash
command > out.txt              # Redirect stdout to file
command >> out.txt             # Append stdout
command 2> err.txt             # Redirect stderr
command > out.txt 2>&1         # Both stdout and stderr to file
command &> out.txt             # Shorthand for above (Bash)
command 2>/dev/null            # Discard stderr
command > /dev/null 2>&1       # Discard all output
command < input.txt            # Read stdin from file
command <<< "string"           # Herestring: feed string as stdin
```

---

## 10. Useful One-Liners

### grep patterns

```bash
# Case-insensitive search
grep -i "error" app.log

# Show only matching part
grep -o '[0-9]\+\.[0-9]\+\.[0-9]\+\.[0-9]\+' access.log

# Invert match (lines NOT matching)
grep -v "DEBUG" app.log

# Count matches
grep -c "ERROR" app.log

# Show filename and line number
grep -rn "TODO" ./src/

# Extended regex
grep -E "^(ERROR|WARN)" app.log

# Print 2 lines before and after match (context)
grep -B2 -A2 "Exception" app.log
```

### awk patterns

```bash
# Print specific column (space-delimited)
awk '{print $2}' file.txt

# Custom delimiter
awk -F: '{print $1, $3}' /etc/passwd

# Filter rows where column 3 > 1000
awk -F: '$3 > 1000 {print $1}' /etc/passwd

# Sum a column
awk '{sum += $1} END {print sum}' numbers.txt

# Print lines between patterns
awk '/START/,/END/' file.txt

# Substitute and print (like sed)
awk '{gsub(/foo/, "bar"); print}' file.txt
```

### sed patterns

```bash
# In-place substitution (first occurrence per line)
sed -i 's/old/new/' file.txt

# Global substitution (all occurrences)
sed -i 's/old/new/g' file.txt

# Delete lines matching pattern
sed -i '/^#/d' file.txt         # Remove comment lines

# Print specific line number
sed -n '5p' file.txt

# Print range of lines
sed -n '10,20p' file.txt

# Insert line before match
sed '/pattern/i\New line here' file.txt

# Append line after match
sed '/pattern/a\New line here' file.txt

# Strip trailing whitespace
sed -i 's/[[:space:]]*$//' file.txt
```

### Practical script one-liners

```bash
# Get script's own directory (robust)
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# Check if running as root
[[ "$EUID" -ne 0 ]] && { echo "Must run as root"; exit 1; }

# Check if a command exists
command -v docker &>/dev/null || { echo "docker not installed"; exit 1; }

# Generate a random string
openssl rand -hex 16

# URL-encode a string
printf '%s' "$str" | jq -sRr @uri

# Get the Nth line of a file
sed -n "${N}p" file.txt

# Deduplicate lines preserving order
awk '!seen[$0]++' file.txt

# Count unique values in column 2
awk '{print $2}' file.txt | sort | uniq -c | sort -rn

# Find and replace across many files
find . -name "*.py" -exec sed -i 's/old/new/g' {} +

# Monitor a log file
tail -f /var/log/syslog | grep --line-buffered "ERROR"
```

---

## 11. Common Gotchas

| Gotcha | Wrong | Right |
|--------|-------|-------|
| Spaces around `=` | `name = "Alice"` | `name="Alice"` |
| Unquoted variables | `cp $src $dst` | `cp "$src" "$dst"` |
| Using `[` with `&&` | `[ $a -gt 1 && $b -lt 5 ]` | `[[ $a -gt 1 && $b -lt 5 ]]` |
| Comparing numbers as strings | `[[ "10" > "9" ]]` (lexicographic) | `[[ 10 -gt 9 ]]` or `(( 10 > 9 ))` |
| Forgetting `"$@"` | `myfunc $@` (word-splits args) | `myfunc "$@"` |
| Using `$*` instead of `$@` | `for a in $*` | `for a in "$@"` |
| Exit code lost in pipe | `cmd \| grep x; echo $?` (grep's code) | `set -o pipefail` at top |
| `cd` failure undetected | `cd /some/dir; rm -rf *` | `cd /some/dir \|\| exit 1; rm -rf *` |
| Globbing unquoted variables | `files=$( ls *.txt ); for f in $files` | `for f in *.txt` directly |
| Subshell variable loss | `cat file \| while read line; do x=$line; done; echo $x` (empty) | `while ... done < file` (no subshell) |

### Detailed explanations

**Spaces in assignment:**
```bash
# WRONG — Bash interprets "name" as a command, " " as an argument
name = "Alice"    # Error: command not found

# RIGHT
name="Alice"
```

**Word splitting with unquoted variables:**
```bash
filename="my file with spaces.txt"

# WRONG — splits into 4 arguments
cp $filename /backup/

# RIGHT — treated as one argument
cp "$filename" /backup/
```

**`[[ ]]` vs `[ ]`:**
```bash
# WRONG — [ requires quoting to avoid errors on empty vars
if [ $var == "yes" ]; then    # Fails if $var is empty → becomes: [ == "yes" ]

# RIGHT — [[ handles empty variables safely
if [[ "$var" == "yes" ]]; then
if [[ $var == "yes" ]]; then  # Also safe inside [[]]
```

**Subshell variable scope in pipes:**
```bash
# WRONG — while runs in subshell; total is lost after pipe
total=0
cat numbers.txt | while read n; do
    (( total += n ))
done
echo "$total"   # Always prints 0

# RIGHT — redirect into while (no subshell)
total=0
while read -r n; do
    (( total += n ))
done < numbers.txt
echo "$total"   # Correct sum
```

**`set -e` and ignored errors:**
```bash
# WRONG assumption — set -e exits on error, but this masks it
set -e
count=$(grep -c "pattern" file.txt)   # Exits if pattern not found (grep returns 1)

# RIGHT — suppress exit for commands that may return non-zero
count=$(grep -c "pattern" file.txt || true)
```

**Accidental glob expansion:**
```bash
# WRONG — if no .txt files exist, $f becomes the literal string "*.txt"
for f in *.txt; do
    process "$f"
done

# RIGHT — guard against empty glob
shopt -s nullglob
for f in *.txt; do
    process "$f"
done
# Or check:
files=( *.txt )
[[ ${#files[@]} -gt 0 ]] && process "${files[@]}"
```
