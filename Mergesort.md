# Ocaml code
`let rec mergeSort ll = match ll with`

  `|[] -> []`

  `|[a] -> [a] `

  `|_ -> match unzip ll with`

    |a,b -> merge (mergeSort a) (mergeSort b);;

`mergeSort myList;;`