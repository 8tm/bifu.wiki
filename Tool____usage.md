## B.I.F.U. Usage

Running all pre-commit tasks (all commands will do the same):

```shell
$ bifu --run pre-commit
$ bifu --run pre-commit --number 0
$ bifu -r pre-commit
$ bifu -r pre-commit -n 0
```

Running all pre-push tasks (all commands will do the same):

```shell
$ bifu --run pre-push
$ bifu --run pre-push --number 0
$ bifu -r pre-push
$ bifu -r pre-push -n 0
```

Running selected pre-commit task (i.e. task no. 3, both commands will do the same):

```shell
$ bifu --run pre-commit --number 3
$ bifu -r pre-commit -n 3
```

Running selected pre-push task (i.e. task no. 5, both commands will do the same):

```shell
$ bifu --run pre-push --number 6
$ bifu -r pre-push -n 6
```
