# Shell Scripting and CLI

Comprehensive reference for Bash scripting — variables, control flow, functions, text processing, and essential CLI tools.

---

## Script Basics

```bash
#!/bin/bash
# or #!/usr/bin/env bash (portable)

set -euo pipefail    # strict mode (recommended)
# -e: exit on error
# -u: error on undefined variables
# -o pipefail: pipe fails if any command fails

# Make executable
chmod +x script.sh
./script.sh

# Debug
bash -x script.sh              # trace every command
set -x                         # enable trace in script
set +x                         # disable trace
```

---

## Variables

```bash
# Assignment (no spaces around =)
name="world"
count=42
readonly PI=3.14159

# Usage
echo "Hello $name"
echo "Hello ${name}"           # explicit boundary
echo "Length: ${#name}"        # string length

# Default values
${var:-default}                # use default if unset/empty
${var:=default}                # set to default if unset/empty
${var:+alt}                    # use alt if set and non-empty
${var:?error msg}              # error if unset/empty

# String operations
${name^}                       # capitalize first letter
${name^^}                      # uppercase all
${name,}                       # lowercase first letter
${name,,}                      # lowercase all
${name:0:5}                    # substring (offset:length)
${name/old/new}                # replace first occurrence
${name//old/new}               # replace all occurrences
${name#pattern}                # remove shortest prefix match
${name##pattern}               # remove longest prefix match
${name%pattern}                # remove shortest suffix match
${name%%pattern}               # remove longest suffix match

# Pathname manipulation
file="/home/user/docs/report.tar.gz"
${file##*/}                    # report.tar.gz (basename)
${file%/*}                     # /home/user/docs (dirname)
${file##*.}                    # gz (extension)
${file%%.*}                    # /home/user/docs/report (remove all extensions)
```

### Special Variables

| Variable | Meaning |
|----------|---------|
| `$0` | Script name |
| `$1` - `$9` | Positional arguments |
| `${10}` | 10th+ argument |
| `$#` | Number of arguments |
| `$@` | All arguments (as separate words) |
| `$*` | All arguments (as single string) |
| `$$` | Current PID |
| `$!` | Last background PID |
| `$?` | Last exit code |
| `$_` | Last argument of previous command |
| `$PPID` | Parent PID |
| `$LINENO` | Current line number |
| `$FUNCNAME` | Current function name |
| `$RANDOM` | Random integer (0-32767) |

---

## Arrays

```bash
# Indexed arrays
arr=(one two three four)
arr[4]=five
echo "${arr[0]}"               # first element
echo "${arr[@]}"               # all elements
echo "${#arr[@]}"              # array length
echo "${!arr[@]}"              # all indices
echo "${arr[@]:1:2}"           # slice (offset:count)

# Append
arr+=(six seven)

# Delete element
unset 'arr[2]'

# Iterate
for item in "${arr[@]}"; do
    echo "$item"
done

# Associative arrays (bash 4+)
declare -A map
map[name]="John"
map[age]=30
echo "${map[name]}"
echo "${!map[@]}"              # all keys
echo "${map[@]}"               # all values

for key in "${!map[@]}"; do
    echo "$key = ${map[$key]}"
done
```

---

## Control Flow

### Conditionals

```bash
# if/elif/else
if [[ condition ]]; then
    commands
elif [[ condition ]]; then
    commands
else
    commands
fi

# [[ ]] vs [ ] — prefer [[ ]] in bash (safer, more features)

# String comparisons
[[ "$a" == "$b" ]]            # equal
[[ "$a" != "$b" ]]            # not equal
[[ "$a" < "$b" ]]             # less than (lexicographic)
[[ -z "$a" ]]                 # empty string
[[ -n "$a" ]]                 # non-empty string
[[ "$a" =~ ^[0-9]+$ ]]        # regex match

# Numeric comparisons
[[ $a -eq $b ]]               # equal
[[ $a -ne $b ]]               # not equal
[[ $a -lt $b ]]               # less than
[[ $a -le $b ]]               # less than or equal
[[ $a -gt $b ]]               # greater than
[[ $a -ge $b ]]               # greater than or equal
# or use (( )): (( a > b )), (( a == b ))

# File tests
[[ -f file ]]                 # regular file exists
[[ -d dir ]]                  # directory exists
[[ -e path ]]                 # exists (any type)
[[ -r file ]]                 # readable
[[ -w file ]]                 # writable
[[ -x file ]]                 # executable
[[ -s file ]]                 # non-empty
[[ -L file ]]                 # symlink
[[ -p file ]]                 # named pipe
[[ -S file ]]                 # socket
[[ file1 -nt file2 ]]         # newer than
[[ file1 -ot file2 ]]         # older than

# Logical operators
[[ cond1 && cond2 ]]          # AND
[[ cond1 || cond2 ]]          # OR
[[ ! cond ]]                  # NOT

# case statement
case "$input" in
    start|begin)
        echo "Starting"
        ;;
    stop|end)
        echo "Stopping"
        ;;
    restart)
        echo "Restarting"
        ;;
    *)
        echo "Unknown: $input"
        ;;
esac
```

### Loops

```bash
# for loop
for i in 1 2 3 4 5; do
    echo "$i"
done

for i in {1..10}; do echo "$i"; done
for i in {0..100..5}; do echo "$i"; done     # step by 5

for file in *.txt; do
    echo "Processing $file"
done

# C-style for
for ((i=0; i<10; i++)); do
    echo "$i"
done

# while loop
while [[ condition ]]; do
    commands
done

# Read file line by line
while IFS= read -r line; do
    echo "$line"
done < input.txt

# Infinite loop
while true; do
    commands
    sleep 1
done

# until loop
until [[ condition ]]; do
    commands
done

# Loop control
break                          # exit loop
continue                       # skip to next iteration
break 2                        # break out of 2 nested loops
```

---

## Functions

```bash
# Definition
greet() {
    local name="$1"
    local greeting="${2:-Hello}"
    echo "$greeting, $name!"
}

# Call
greet "World"                  # "Hello, World!"
greet "World" "Hi"             # "Hi, World!"

# Return values (exit code 0-255)
is_even() {
    (( $1 % 2 == 0 ))
}

if is_even 4; then
    echo "even"
fi

# Return string via stdout
get_date() {
    date +%Y-%m-%d
}
today=$(get_date)

# Local variables
my_func() {
    local x=10                 # local scope
    echo "$x"
}
```

---

## I/O and Redirection

```bash
# Standard streams
# 0 = stdin, 1 = stdout, 2 = stderr

command > file                 # stdout to file (overwrite)
command >> file                # stdout to file (append)
command 2> file                # stderr to file
command 2>&1                   # stderr to stdout
command &> file                # both stdout+stderr to file
command &>> file               # both, append
command < file                 # stdin from file
command <<< "string"           # here-string

# Here document
cat <<EOF
Hello $name
Today is $(date)
EOF

cat <<'EOF'                    # no variable expansion
Literal $name and $(date)
EOF

# Pipe
command1 | command2
command1 |& command2           # pipe stdout+stderr

# Process substitution
diff <(ls dir1) <(ls dir2)
while read -r line; do echo "$line"; done < <(command)

# tee (write to file and stdout)
command | tee output.log
command | tee -a output.log    # append

# /dev/null (discard)
command > /dev/null 2>&1
command &> /dev/null

# File descriptors
exec 3> output.txt             # open fd 3 for writing
echo "hello" >&3
exec 3>&-                      # close fd 3
```

---

## Text Processing

### grep

```bash
grep "pattern" file
grep -i "pattern" file         # case-insensitive
grep -r "pattern" dir/         # recursive
grep -rn "pattern" dir/        # with line numbers
grep -v "pattern" file         # invert match
grep -c "pattern" file         # count matches
grep -l "pattern" *.txt        # files with matches
grep -L "pattern" *.txt        # files without matches
grep -w "word" file            # whole word only
grep -E "regex" file           # extended regex (egrep)
grep -P "perl-regex" file      # Perl-compatible regex
grep -o "pattern" file         # only matching part
grep -A 3 "pattern" file      # 3 lines after match
grep -B 3 "pattern" file      # 3 lines before match
grep -C 3 "pattern" file      # 3 lines context
```

### sed

```bash
sed 's/old/new/' file          # replace first per line
sed 's/old/new/g' file         # replace all
sed -i 's/old/new/g' file     # in-place edit
sed -i.bak 's/old/new/g' file # in-place with backup
sed -n '5,10p' file            # print lines 5-10
sed '5d' file                  # delete line 5
sed '/pattern/d' file          # delete matching lines
sed '/pattern/a\new line' file # append after match
sed '/pattern/i\new line' file # insert before match
sed '3i\inserted line' file    # insert at line 3
sed 's/^/prefix/' file         # add prefix to every line
sed 's/$/ suffix/' file        # add suffix to every line
sed -E 's/([0-9]+)/[\1]/g' file  # extended regex with groups
```

### awk

```bash
awk '{print $1}' file          # first field (whitespace-delimited)
awk -F: '{print $1, $3}' /etc/passwd    # custom delimiter
awk '{print NR, $0}' file     # line numbers
awk '/pattern/ {print}' file   # matching lines
awk '$3 > 100 {print $1, $3}' file     # conditional
awk '{sum += $1} END {print sum}' file  # sum column
awk '{sum += $1; n++} END {print sum/n}' file  # average
awk '!seen[$0]++' file         # deduplicate (preserve order)
awk 'BEGIN {OFS=","} {print $1, $2}' file  # output separator
awk 'NR==FNR {a[$1]; next} $1 in a' file1 file2  # intersection
awk '{print length, $0}' file | sort -rn  # sort by line length
```

### sort / uniq / cut / tr / wc

```bash
# sort
sort file                      # alphabetical
sort -n file                   # numeric
sort -rn file                  # reverse numeric
sort -t: -k3 -n /etc/passwd   # by 3rd field, delim :
sort -u file                   # unique (sorted)
sort -h file                   # human-readable sizes (1K, 2M)

# uniq (requires sorted input)
sort file | uniq               # deduplicate
sort file | uniq -c            # count occurrences
sort file | uniq -d            # only duplicates
sort file | uniq -u            # only unique

# cut
cut -d: -f1 /etc/passwd        # field 1, delimiter :
cut -d, -f1,3 file.csv         # fields 1 and 3
cut -c1-10 file                # characters 1-10

# tr
tr 'a-z' 'A-Z' < file         # uppercase
tr -d '[:digit:]' < file       # delete digits
tr -s ' ' < file               # squeeze spaces
tr '\n' ',' < file             # newlines to commas

# wc
wc -l file                    # line count
wc -w file                    # word count
wc -c file                    # byte count
wc -m file                    # character count
```

### xargs

```bash
find . -name "*.log" | xargs rm
find . -name "*.log" -print0 | xargs -0 rm     # null-delimited (handles spaces)
echo "a b c" | xargs -n1 echo                   # one per line
find . -name "*.py" | xargs -P4 -I{} pylint {}  # parallel, 4 at a time
cat urls.txt | xargs -P10 -I{} curl -sO {}      # parallel downloads
```

---

## Essential CLI Tools

### find

```bash
find . -name "*.txt"                       # by name
find . -iname "*.txt"                      # case-insensitive
find . -type f                             # files only
find . -type d                             # directories only
find . -size +100M                         # larger than 100MB
find . -mtime -7                           # modified in last 7 days
find . -mmin -30                           # modified in last 30 minutes
find . -user root                          # owned by root
find . -perm 755                           # exact permissions
find . -perm /u+x                          # user executable
find . -empty                              # empty files/dirs
find . -name "*.log" -delete               # find and delete
find . -name "*.sh" -exec chmod +x {} \;   # exec for each
find . -name "*.sh" -exec chmod +x {} +    # exec batched (faster)
find . -name "*.tmp" -newer reference.txt  # newer than file
find . \( -name "*.txt" -o -name "*.md" \)  # OR conditions
find . -not -name "*.pyc"                  # NOT
find . -maxdepth 2 -name "*.conf"          # limit depth
```

### Other Essentials

```bash
# date
date                                       # current date/time
date +%Y-%m-%d                             # formatted
date +%s                                   # epoch seconds
date -d "2 days ago" +%Y-%m-%d             # relative
date -d @1705300000                        # from epoch

# tar
tar czf archive.tar.gz dir/               # create gzip
tar cjf archive.tar.bz2 dir/              # create bzip2
tar cJf archive.tar.xz dir/               # create xz
tar xzf archive.tar.gz                    # extract gzip
tar xzf archive.tar.gz -C /dest/          # extract to dir
tar tzf archive.tar.gz                    # list contents

# rsync
rsync -avz source/ dest/                  # archive, verbose, compress
rsync -avz --delete source/ dest/         # mirror (delete extra)
rsync -avz -e ssh source/ host:dest/      # over SSH
rsync -avzn source/ dest/                 # dry run

# curl
curl -O https://example.com/file           # download
curl -o output.txt https://example.com     # custom output name
curl -L url                                # follow redirects
curl -s url                                # silent
curl -I url                                # headers only
curl -X POST -d '{"key":"val"}' -H "Content-Type: application/json" url
curl -u user:pass url                      # basic auth

# jq (JSON)
echo '{"name":"John","age":30}' | jq .name
echo '{"items":[1,2,3]}' | jq '.items[]'
echo '{"items":[1,2,3]}' | jq '.items | length'
cat data.json | jq '.[] | select(.age > 25)'
cat data.json | jq -r '.name'             # raw string output

# watch
watch -n 5 'df -h'                         # repeat every 5s
watch -d 'free -m'                         # highlight changes
```

---

## Subshells and Command Substitution

```bash
# Command substitution
result=$(command)
result=$(ls -la | wc -l)
today=$(date +%Y-%m-%d)

# Arithmetic
result=$((3 + 5))
(( count++ ))
(( x = y * 2 + z ))

# Subshell (changes don't affect parent)
(cd /tmp && run_command)       # cd only affects subshell
x=1; (x=2; echo "$x"); echo "$x"   # prints 2, then 1

# Command grouping (current shell)
{ cmd1; cmd2; } > output.log
```

---

## Traps and Error Handling

```bash
# Trap signals
trap 'echo "Caught SIGINT"; exit 1' INT
trap 'cleanup_function' EXIT           # run on exit (any reason)
trap 'echo "Error on line $LINENO"; exit 1' ERR

# Cleanup pattern
cleanup() {
    rm -f "$tmpfile"
}
trap cleanup EXIT
tmpfile=$(mktemp)

# Error handling
set -e                         # exit on first error
set -o pipefail                # pipe fails if any command fails
command || { echo "Failed"; exit 1; }
command || true                # ignore error
if ! command; then
    echo "command failed"
fi
```
