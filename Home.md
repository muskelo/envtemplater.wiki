# О envtemplater

В качестве шаблонизатора используется https://pkg.go.dev/text/template. envtemplater предоставляет обертку для шаблонизации файлов и  контекст с методотами для взаимодействия с переменными окружения.


# Использование

Шаблонизания директории
```
envtemplater -ef envFile -id inputDir -od outputDir
```
Шаблонизация файла
```
envtemplater -ef envFile -if inputFile -of outputFile 
```


# Флаги
```
Usage of envtemplater:
  -ef string
        Environment file
  -id string
        Input dir
  -if string
        Input file
  -od string
        Output dir
  -of string
        Output file
```


# Методы

1. Env _string_
```
{{ .Env "HOME" }}
```
Вставляет перменную окружения
```
/home/muskelo
```

2. Exist _string_ and NotExist _string_
```
- - -
{{ if .Exist "HOME" }}
"HOME" exist !!!!
{{ end }}
- - -
{{ if .NotExist "HAHAHA" }}
"HAHAHA" not exist !!!!
{{ end }}
- - -
```
Проверяет существует переменная или нет
```
- - -

"HOME" exist !!!!

- - -

"HAHAHA" not exist !!!!

- - -
```

3. List _string_ _string_
```
{{ range .List "PATH" ":" -}}
Path={{ . }}
{{ end -}}
```
Пытается трансформировать переменную среды в список
```
Path=/home/muskelo/go/bin
Path=/home/muskelo/.local/bin
Path=/usr/local/go/bin
Path=/home/muskelo/go/bin
Path=/home/muskelo/.local/bin
Path=/usr/local/go/bin
Path=/usr/local/bin
Path=/usr/bin
Path=/bin
Path=/usr/games
```

4. Dict _string_ _string_ _string_
```
{{ range $key, $value := .Dict "DICT" ";" "=" -}}
Key={{ $key }} Value={{ $value }}
{{ end -}}
```
Пытается трансформировать переменную в словарь (DICT="key1=value1;key2=value2")
```
Key=key1 Value=value1
Key=key2 Value=value2
```