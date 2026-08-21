git config --global alias.cp-fresh '!f() { git cherry-pick --no-commit "$1" && git commit --reuse-message="$1" --reset-author; }; f'
v

git config --global alias.cp-fresh '!f() { for c in "$@"; do git cherry-pick --no-commit "$c" && git commit --reuse-message="$c" --reset-author || return; done; }; f'
