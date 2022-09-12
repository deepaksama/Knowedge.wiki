### Installation

#### Pull image from docker

   >```
   >    docker pull gollumwiki/gollum:master
   >```

#### Run

   >    ```
   >       docker run --rm -p 4567:4567 -v $(pwd):/wiki gollumwiki/gollum:master
   >    ```

#### Access
   > http://127.0.0.1:4567/ 

### Ref
   > https://github.com/gollum/gollum/wiki/Gollum-via-Docker
