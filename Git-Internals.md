https://git-scm.com/book/en/v2/Git-Internals-Git-Objects

git hash-object -w test.txt

git cat-file -p *complete hash*
git cat-file -t *complete hash*

git update-index --add --cacheinfo 100644 *complete blob-hash* test.txt
git write-tree

echo 'first commit' | git commit-tree *tree-hash*

git update-ref refs/heads/master *complete commit-hash*

git symbolic-ref HEAD refs/heads/master