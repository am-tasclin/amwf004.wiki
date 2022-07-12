
Для розгортання необхідно Java, git, gradle

> Версія Java дивись build.gradle файл, актуальна 11 .
> 
> Варіанти запуску мікросервісу 
>> Напряму: > gradle bootRun
>> 
>> Через створення окремого скомпільованого пакунку, jar файл: > gradle clean build



```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```
https://github.blog/2022-02-14-include-diagrams-markdown-files-mermaid/


```mermaid
sequenceDiagram
    participant user
    participant [example](example.com)
    participant iframe
    participant ![viewscreen](./.tiny-icon.png)
    user->>dotcom: Go to the [example](example.com) page
    dotcom->>iframe: loads html w/ iframe url
    iframe->>viewscreen: request template
    viewscreen->>iframe: html & javascript
    iframe->>dotcom: iframe ready
    dotcom->>iframe: set mermaid data on iframe
    iframe->>iframe: render mermaid
```
