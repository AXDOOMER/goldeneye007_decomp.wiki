Welcome to the goldeneye007_decomp wiki!

Scripts to rewrite authors:

```bash
#!/usr/bin/env bash
# =============================================================================
# git-reauthor-all.sh
# 
# A safe, reusable script that uses `git filter-repo` to rewrite EVERY commit
# in the current repository so that the author (and committer) is changed to
# the same new name and email.
#
# You do NOT need to know or specify any old emails — the change is applied
# unconditionally to every commit.
#
# Usage:
#   ./git-reauthor-all.sh
#   (or pass name/email as arguments: ./git-reauthor-all.sh "New Name" new@email.com)
#
# Requirements:
#   - git-filter-repo must be installed (`pip install git-filter-repo` or
#     your system's package manager).
#   - Run this script from inside the Git repository you want to rewrite.
# =============================================================================

set -euo pipefail

# ----------------------------- Safety checks ---------------------------------
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "❌ Error: This script must be run from inside a Git repository." >&2
  exit 1
fi

# Check that git filter-repo is available
if ! git filter-repo --version >/dev/null 2>&1; then
  echo "❌ Error: 'git filter-repo' command not found." >&2
  echo "   Install it with: pip install git-filter-repo" >&2
  echo "   (or follow the instructions at https://github.com/newren/git-filter-repo)" >&2
  exit 1
fi

# ----------------------------- Get new author info ---------------------------
if [ $# -eq 2 ]; then
  NEW_NAME="$1"
  NEW_EMAIL="$2"
else
  echo "🔄 This will rewrite the author AND committer on EVERY commit in the repo."
  echo "   This operation is irreversible (history will be rewritten)."
  echo "   Make sure you have a backup or have pushed the current history elsewhere."
  echo

  read -r -p "Enter the new author name: " NEW_NAME
  read -r -p "Enter the new author email: " NEW_EMAIL

  if [ -z "${NEW_NAME}" ] || [ -z "${NEW_EMAIL}" ]; then
    echo "❌ Error: Name and email cannot be empty." >&2
    exit 1
  fi
fi

# ----------------------------- Build the callback ----------------------------
# We use single-quoted Python string literals (b'...') and escape any embedded
# single quotes so the callback works for any name/email (even those containing ').

ESCAPED_NAME="${NEW_NAME//\'/\\\'}"
ESCAPED_EMAIL="${NEW_EMAIL//\'/\\\'}"

CALLBACK=$(cat <<'EOF'
commit.author_name = b'REPLACE_NAME'
commit.author_email = b'REPLACE_EMAIL'
commit.committer_name = b'REPLACE_NAME'
commit.committer_email = b'REPLACE_EMAIL'
EOF
)

CALLBACK="${CALLBACK//REPLACE_NAME/${ESCAPED_NAME}}"
CALLBACK="${CALLBACK//REPLACE_EMAIL/${ESCAPED_EMAIL}}"

# ----------------------------- Confirmation ----------------------------------
echo
echo "⚠️  You are about to change the author and committer on ALL commits to:"
echo "   Name : ${NEW_NAME}"
echo "   Email: ${NEW_EMAIL}"
echo
read -r -p "Type 'YES' to confirm and proceed: " CONFIRM

if [ "${CONFIRM}" != "YES" ]; then
  echo "Aborted."
  exit 0
fi

# ----------------------------- Run the rewrite -------------------------------
echo "🚀 Rewriting history with git filter-repo..."
git filter-repo \
  --force \
  --commit-callback "${CALLBACK}"

echo
echo "✅ Done! All commits now have author/committer:"
echo "   ${NEW_NAME} <${NEW_EMAIL}>"
echo
echo "💡 Next steps:"
echo "   • If this repo is shared, you will need to force-push:"
echo "       git push --force --tags origin 'refs/heads/*'"
echo "   • Your local clones will need to be re-cloned or reset."
echo "   • Consider adding a .mailmap file if you want to keep a clean history going forward."
echo
echo "History has been rewritten. You may want to run 'git log --pretty=fuller' to verify."
``` 

```bash
#!/bin/bash
# =============================================================================
# Git Author Rewriter using git filter-repo + mailmap
# 
# This script:
#   1. Scans the entire repository history for every unique author and committer.
#   2. Generates a .mailmap file that maps EVERYONE to the same user:
#        axdoomer <alexandre-xavier@live.ca>
#   3. Runs git filter-repo to rewrite all commits (author + committer fields).
#
# WARNING:
#   • This rewrites Git history permanently (all commit SHAs will change).
#   • You will need to force-push afterwards (`git push --force-with-lease`).
#   • A backup of the original repo is created in `.git/filter-repo/` (you can
#     restore with `git filter-repo --restore` if needed).
#   • Run this in a fresh clone if you want to be extra safe.
# =============================================================================

set -euo pipefail

NEW_NAME="axdoomer"
NEW_EMAIL="alexandre-xavier@live.ca"
MAILMAP_FILE=".mailmap.tmp"

echo "=== Generating mailmap to map everything to ${NEW_NAME} <${NEW_EMAIL}> ==="

# Remove any old temp mailmap
rm -f "$MAILMAP_FILE"

# Get ALL unique authors AND committers (some repos have different committer info)
{
    git log --all --format='%an <%ae>'
    git log --all --format='%cn <%ce>'
} | sort -u | while read -r old_identity; do
    # Skip empty lines (just in case)
    [[ -n "$old_identity" ]] || continue
    echo "${NEW_NAME} <${NEW_EMAIL}> ${old_identity}" >> "$MAILMAP_FILE"
done

echo "   → Generated $(wc -l < "$MAILMAP_FILE") mapping rules in ${MAILMAP_FILE}"

echo "=== Rewriting all commits with git filter-repo ==="

# The --force flag allows the rewrite even if the repo was previously filtered
git filter-repo \
    --mailmap "$MAILMAP_FILE" \
    --force

# Cleanup the temporary mailmap (it is no longer needed after the rewrite)
rm -f "$MAILMAP_FILE"

echo "=== DONE! ==="
echo "All commits now have author and committer:"
echo "    ${NEW_NAME} <${NEW_EMAIL}>"
echo ""
echo "Next steps:"
echo "  1. git push --force-with-lease --all   (or --tags if you have tags)"
echo "  2. Tell your teammates to re-clone the repo (old clones will have conflicts)."
echo ""
echo "Backup of original history is in .git/filter-repo/ if you need to restore."
``` 

