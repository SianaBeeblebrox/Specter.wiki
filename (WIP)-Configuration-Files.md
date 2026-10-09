# Overview
Specter

# Example
```groovy
[
    /**
     * User's first and last name
     */
    name: 'Jane Doe',
    age: 23,
    details: [
        favorite_color: new com.example.Color(0xff00ff),
        favorite_number: 11+2*3
    ],
    tags: ['uwu', 'o/']
]
```

# Notes
+ [`io.github.sianabeeblebrox.specter.config.*`](https://github.com/SianaBeeblebrox/Specter/tree/main/src/main/java/io/github/sianabeeblebrox/specter/config) can be used independent of the rest of Specter!
+ While a powerful intended feature, parsing config can execute arbitrary Groovy code!
+ File extension is irrelevant for parsing configuration files; however, don't use one that Specter will load automatically if placing configuration files within the mods folder! Try creating a file association in your editor if you want syntax highlighting.
+ For more details, see the [Javadoc](https://github.com/SianaBeeblebrox/Specter/blob/main/src/main/java/io/github/sianabeeblebrox/specter/config/Config.java).