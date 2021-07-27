Hard-coded plugin names for workflows can be found via the command

```bash
grep -rohP '(?<=")pl-.+?(?=")' src/store/workflows | sort | uniq
```

Assert these are registered into a CUBE:

```bash

CUBE_ADDR="https://cube.chrisproject.org/api/v1/"
CUBE_USER="chris:chris1234"


for plname in $(grep -rohP '(?<=")pl-.+?(?=")' src/store/workflows | sort | uniq); do
  curl -su "$CUBE_USER" "$CUBE_ADDR/plugins/search/?name_exact=$plname" \
    -H Accept:application/json \
      | jq -r '.results[] | .name + " " + .version'
done
```
