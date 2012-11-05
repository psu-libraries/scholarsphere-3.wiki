>git checkout release
>git rebase master
>rspec
>cucumber
>git tag -a -m "Tagging release 1.0" v1.0
>git push github release
>git push github --tags