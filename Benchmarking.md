# Server Benchmark
### For ARM 
`wget https://raw.githubusercontent.com/amit0535/snippets/main/benchmark.sh && chmod +x benchmark.sh && sh benchmark.sh`

### Using DD 
`dd if=/dev/zero of=/tmp/test1.img bs=1G count=1 oflag=dsync`

`dd if=/dev/zero of=/tmp/test1.img bs=64 count=1000 oflag=dsync`

#### Without Cache
_dd if=/dev/zero of=/tmp/test1.img bs=1G count=1 **oflag=direct**_

