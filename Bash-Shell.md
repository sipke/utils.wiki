
https://stackoverflow.com/questions/4990575/need-bash-shell-script-for-reading-name-value-pairs-from-a-file
`read_properties()`
`{`
  `file=""`
  `while IFS="=" read -r key value; do`
    `case "$key" in`
      `'#'*) ;;`
      `*)`
        `eval "$key=\"$value\""`
    `esac`
  `done < "$file"`
`}`

