git config --global alias.cp-fresh '!f() { git cherry-pick --no-commit "$1" && git commit --reuse-message="$1" --reset-author; }; f'
v

git config --global alias.cp-fresh '!f() { for c in "$@"; do git cherry-pick --no-commit "$c" && git commit --reuse-message="$c" --reset-author || return; done; }; f'

git config --global alias.cp-fresh '!f() { for c in "$@"; do git cherry-pick --no-commit "$c" || return; git show -s --format=%B "$c" | sed "1s/^[^:]*: //" | git commit --reset-author -F - || return; done; }; f'

git config --global alias.cp-fresh '!f() { for c in "$@"; do git cherry-pick --no-commit "$c" || return; git show -s --format=%B "$c" | sed "1s/^[^:]*: //" | git commit -F - || return; done; }; f'

git config --global alias.cp-fresh '!f() { for c in "$@"; do git cherry-pick --no-commit "$c" || return; git show -s --format=%B "$c" | sed -E "1s/\([^)]*\): /: /" | git commit -F - || return; done; }; f'

git config --global alias.cp-fresh '!f() { for c in "$@"; do git cherry-pick -n "$c" || return; git show -s --format=%B "$c" | sed -E "1s/\([^)]*\): /: /" | git commit -F - || return; done; }; f'

git config --global alias.cp-fresh '!f() { for c in "$@"; do git cherry-pick --no-commit "$c" || return 1; git show -s --format=%B "$c" | sed "1s/([^()]*)//" | git commit -F - || return 1; done; }; f'

git config --global alias.cp-fresh '!f() { for c in "$@"; do git cherry-pick -n "$c" || return; git show -s --format=%B "$c" | sed "1{s/([^)]*)//; s/（[^）]*）//;}" | git commit -F - || return; done; }; f'