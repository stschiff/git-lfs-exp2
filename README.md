# Steps

git init
git lfs install
git track "*.bin"

-- create `file.bin` and `file.txt` with arbitrary content

git config -f .lfsconfig lfs.url https://gitlab.gwdg.de/stephan.schiffels/git-lfs-exp2.git/info/lfs

-- add all files with `git add`
git commit -m "initial commit"