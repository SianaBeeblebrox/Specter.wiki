# Overview

# Example
```groovy
[
    /**
     * User's first and last name
     *&#47;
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
+ While a powerful intended feature, parsing config can execute arbitrary Groovy code!
+ File extension is irrelevant for parsing configuration files; however, don't use one that Specter will load automatically if placing configuration files within the mods folder! Try creating a file association in your editor if you want syntax highlighting.