# Export All Git Stashes to Patch Files (Fish Shell Script)

This script exports every Git stash into individual `.patch` files, making it easy to back them up or share them.

## Script

```fish
# Get all stash entries
set stashes (git stash list)

# Counter for filenames
set i 0

for line in $stashes
    # Extract stash reference (e.g., stash@{0})
    set stash_ref (string split -f1 ':' $line)

    # Extract stash message, sanitize it for filenames
    set stash_msg (string sub -s (math (string length $stash_ref) + 3) $line | string replace -ra '[^a-zA-Z0-9]' '_')

    # Build filename like: stash_0_message.patch
    set filename "stash_"$i"_"$stash_msg".patch"

    # Export stash to patch file
    git stash show -p --include-untracked $stash_ref > $filename

    echo "Exported $stash_ref to $filename"

    # Increment counter
    set i (math $i + 1)
end
