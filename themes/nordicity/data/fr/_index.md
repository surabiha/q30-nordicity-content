{{ $myData := index .Site.Data .Lang }}
{{with $myData.about}}
—----------
{{end}}