# DevOps, CI/CD Pipeline aur Docker --- Beginner Notes

> Simple Roman English notes for GitHub.\
> Topic: DevOps, CI/CD, Docker, Images, Containers aur basic Docker
> commands.

------------------------------------------------------------------------

## 1. DevOps kya hai?

**DevOps** ek working approach hai jisme Development (developers) aur
Operations (IT/Server team) mil kar software ko fast, reliable aur
safely build, test aur deploy karte hain.

### Simple example

Socho ek restaurant hai:

-   **Development team:** New food/recipe prepare karti hai.
-   **Operations team:** Kitchen, staff aur delivery manage karti hai.
-   **DevOps:** Dono teams ke kaam ko coordinate aur automate karta hai,
    taake customer ko order jaldi aur achi quality mein mile.

**DevOps ka goal:** Software ko jaldi release karna, errors kam karna,
aur deployment ko reliable banana.

------------------------------------------------------------------------

## 2. CI/CD Pipeline kya hoti hai?

CI/CD pipeline automated steps ka process hai jo code ko check, test aur
deploy karne mein help karta hai.

### CI --- Continuous Integration

Jab developer code mein changes karta hai aur GitHub par push karta hai,
system automatically code ko build aur test kar sakta hai.

**Example:** Developer ne website ka code update kiya. CI automatically
check karega ke code build ho raha hai ya tests pass ho rahe hain.

### CD --- Continuous Delivery / Continuous Deployment

-   **Continuous Delivery:** Code test hone ke baad deployment ke liye
    ready hota hai; production mein release karne ke liye aksar approval
    chahiye hoti hai.
-   **Continuous Deployment:** Tests pass hon to code automatically
    production mein deploy ho sakta hai.

### Simple CI/CD flow

``` text
Developer writes code
        |
        v
   Git / GitHub
        |
        v
   CI: Build + Test
        |
        v
   CD: Release / Deploy
        |
        v
   Application is live
```

**Example tools:** GitHub Actions, Jenkins, GitLab CI/CD.

------------------------------------------------------------------------

## 3. Docker kya hai?

**Docker** ek platform/tool hai jo application ko uski required files,
libraries aur dependencies ke saath package karke container mein run
karne mein help karta hai.

### Docker kyun use karte hain?

-   Application ko different environments mein consistent chalane ke
    liye.
-   "Mere laptop par chal raha hai, server par nahi" wali problem kam
    karne ke liye.
-   Application ko quickly start aur stop karne ke liye.
-   Deployment aur testing ko easy banane ke liye.
-   Multiple isolated applications run karne ke liye.

### Simple example

Socho aap lunch box mein food pack karti hain. Food ke saath required
cheezein bhi pack hain, is liye doosri jagah le ja kar bhi meal use kar
sakti hain.

Docker image application ka packaged template hai; container us image se
chalne wali application instance hai.

------------------------------------------------------------------------

## 4. Docker Image aur Container mein farq

  -----------------------------------------------------------------------
  Docker Image                        Docker Container
  ----------------------------------- -----------------------------------
  Image ek template/blueprint hoti    Container image se create/run hota
  hai.                                hai.

  Is mein app aur required            Is mein running application process
  dependencies hoti hain.             hota hai.

  Image ko build ya download/pull     Container ko create, start, stop
  karte hain.                         aur remove karte hain.

  Ek image se multiple containers ban Har container apni separate
  sakte hain.                         instance hoti hai.

  Image normally read-only layers par Container ke paas writable layer
  based hoti hai.                     hoti hai.
  -----------------------------------------------------------------------

### Analogy

-   **Image:** Cake ki recipe / mould.
-   **Container:** Us recipe se bana hua actual cake.

Ek hi image se multiple containers run kiye ja sakte hain.

``` text
             Docker Image
            /      |      \
           v       v       v
      Container  Container  Container
          1          2          3
```

**Yaad rakhein:** Image = template. Container = image se bana hua
running ya stopped instance.

------------------------------------------------------------------------

## 5. Docker ke basic commands

> Commands terminal mein run hoti hain. Docker Desktop ya Docker Engine
> running hona chahiye.

### A. Docker version check karna

``` bash
docker --version
```

Docker installed hai ya nahi, version show karta hai.

### B. Running containers dekhna

``` bash
docker ps
```

Sirf currently running containers show karta hai.

### C. Sab containers dekhna

``` bash
docker ps -a
```

Running, stopped aur exited containers show karta hai.

### D. Images dekhna

``` bash
docker images
```

Local system par available Docker images show karta hai.

### E. Container start karna

``` bash
docker start CONTAINER_NAME_OR_ID
```

Pehle se created stopped container ko start karta hai.

Example:

``` bash
docker start mycontainer
```

### F. Container stop karna

``` bash
docker stop CONTAINER_NAME_OR_ID
```

Running container ko gracefully stop karta hai.

Example:

``` bash
docker stop mycontainer
```

### G. Container remove karna

``` bash
docker rm CONTAINER_NAME_OR_ID
```

Stopped container ko remove karta hai.

Example:

``` bash
docker rm mycontainer
```

**Important:** Running container ko remove karne se pehle stop karein.
`docker rm -f` running container ko forcefully stop karke remove kar
sakta hai, lekin beginner practice mein pehle `docker stop` use karein.

### H. Live container activity dekhna

``` bash
docker stats
```

Running containers ki live resource usage show karta hai, jaise CPU,
memory, network aur block I/O.

Band karne ke liye `Ctrl + C` press karein.

### I. Container logs dekhna

``` bash
docker logs CONTAINER_NAME_OR_ID
```

Container ki logs show karta hai.

Live logs follow karne ke liye:

``` bash
docker logs -f CONTAINER_NAME_OR_ID
```

Logs follow karna stop karne ke liye `Ctrl + C` press karein. Is se
container stop nahi hota.

### J. Container ki details dekhna

``` bash
docker inspect CONTAINER_NAME_OR_ID
```

Container ki detailed configuration aur state show karta hai.

------------------------------------------------------------------------

## 6. Practice: Apna pehla container run karein

Nginx ek web server hai. Is example mein Docker Hub se Nginx image
download hogi aur container start hoga.

### Step 1 --- Nginx container run karein

``` bash
docker run -d --name mynginx -p 8080:80 nginx
```

Command ka matlab:

-   `docker run` --- container create aur start karta hai.
-   `-d` --- background mein run karta hai.
-   `--name mynginx` --- container ka naam set karta hai.
-   `-p 8080:80` --- laptop ka port 8080, container ke port 80 se
    connect karta hai.
-   `nginx` --- image ka naam hai.

### Step 2 --- Running container check karein

``` bash
docker ps
```

List mein `mynginx` nazar aana chahiye.

### Step 3 --- Browser mein website check karein

``` text
http://localhost:8080
```

Agar Nginx welcome page show ho, container web server successfully run
kar raha hai.

### Step 4 --- Container stop karein

``` bash
docker stop mynginx
```

### Step 5 --- All containers check karein

``` bash
docker ps -a
```

`mynginx` ab stopped/exited state mein show hona chahiye.

### Step 6 --- Container dobara start karein

``` bash
docker start mynginx
```

### Step 7 --- Container remove karein

Pehle stop karein:

``` bash
docker stop mynginx
```

Phir remove karein:

``` bash
docker rm mynginx
```

**Note:** Container remove karne se us container ki writable-layer
changes remove ho sakti hain. Important data ko volumes ya suitable
storage mein rakhna chahiye.

------------------------------------------------------------------------

## 7. Quick revision

  -----------------------------------------------------------------------
  Question                            Short answer
  ----------------------------------- -----------------------------------
  DevOps kya hai?                     Development aur Operations ko
                                      collaborate aur automate karne ka
                                      approach.

  CI kya hai?                         Code changes ko regularly integrate
                                      karke automatically build/test
                                      karna.

  CD kya hai?                         Tested code ko release ya deploy
                                      karna.

  Docker kya hai?                     Applications ko containers mein
                                      package aur run karne ka platform.

  Image kya hai?                      Container banane ka template.

  Container kya hai?                  Image se create hui isolated
                                      application instance.

  `docker ps`?                        Running containers.

  `docker ps -a`?                     All containers, including stopped.

  `docker images`?                    Local images.

  `docker stop`?                      Container stop.

  `docker start`?                     Existing container start.

  `docker rm`?                        Stopped container remove.

  `docker stats`?                     Live resource usage.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 8. Beginner practice tasks

1.  `docker --version` run karein.
2.  `docker images` run karein.
3.  Nginx container run karein using the command above.
4.  `docker ps` se running container check karein.
5.  `docker stats` se live usage dekhein.
6.  `docker stop mynginx` run karein.
7.  `docker ps -a` se stopped container dekhein.
8.  Container ko dobara start karein.
9.  Practice complete hone par container stop aur remove karein.

------------------------------------------------------------------------

## Important safety reminders

-   `docker rm` container remove karta hai, image nahi.
-   `docker rmi` image remove karta hai; pehle ensure karein ke image
    kisi required container ke kaam nahi aa rahi.
-   `docker ps` sirf running containers show karta hai; stopped
    containers ke liye `docker ps -a` use karein.
-   `docker stats` live resource usage dikhata hai; ye container ki list
    ka replacement nahi hai.
-   Production environment mein containers remove karne se pehle data
    persistence, volumes aur backups check karein.

**Learning path:** Linux basics → Git/GitHub → Docker → CI/CD → Cloud
deployment (AWS).
