# Fish shell script to export all Git stashes to patch files

set stashes (git stash list)

set i 0
for line in $stashes
    set stash_ref (string split -f1 ':' $line)
    set stash_msg (string sub -s (math (string length $stash_ref) + 3) $line | string replace -ra '[^a-zA-Z0-9]' '_')
    set filename "stash_"$i"_"$stash_msg".patch"
    git stash show -p --include-untracked $stash_ref > $filename
    echo "Exported $stash_ref to $filename"
    set i (math $i + 1)
end
