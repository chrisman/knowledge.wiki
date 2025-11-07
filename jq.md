# jq

> json query

## Mapping a value

jq 'map(.Notes |= gsub("\n"; "\n\n"))

## Assigning values

jq '.date as $date | .exercise[] | .name as $name | .set[] * { date: $date, name: $name }'

## Resources

- https://stedolan.github.io/jq/tutorial/
- https://stedolan.github.io/jq/manual/
- https://gist.github.com/olih/f7437fb6962fb3ee9fe95bda8d2c8fa4
- https://schoeffm.github.io/posts/jq-by-example/
- https://qmacro.org/blog/posts/2022/05/06/converting-strings-to-objects-with-jq/
- https://notes.billmill.org/programming/json/jq.html
- https://github.com/fadado/JBOL#-jbol-
- https://github.com/fadado/JBOL/blob/master/fadado.github.io/array/array.jq
