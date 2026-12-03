# Docker Components – Simple Roman English Notes

## Docker Architecture ka simple idea

Docker mein different components mil kar application ko container ke andar run karte hain.

Isko restaurant ki example se samajhte hain:

Aap customer hain. Aap waiter ko order dete hain. Waiter order kitchen tak pohanchata hai. Kitchen manager kaam organize karta hai. Phir worker actual cooking karta hai. Restaurant ke raaste aur communication system logon ko connect karte hain.

Docker mein bhi isi tarah different parts kaam karte hain.

## 1. You (User)

**Meaning:** You woh person hain jo Docker use karta hai aur command deta hai.

**Analogy:** Restaurant ka customer jo waiter ko order deta hai.

**Example:** Aap terminal mein likhte hain:

```bash
docker run nginx
```

Yani aap Docker ko keh rahe hain ke Nginx ka container run karo.

## 2. Docker CLI

**Full form:** Docker Command Line Interface

**Meaning:** CLI woh tool hai jahan aap Docker commands type karte hain. CLI aapki command ko Docker API ke through Docker Engine tak bhejta hai.

**Analogy:** Restaurant ka waiter. Customer ki request leta hai aur kitchen tak pohanchata hai.

**Examples:**

```bash
docker ps
docker images
docker run nginx
docker stop mycontainer
```

## 3. Docker API

**Meaning:** API communication ka interface hai. Docker CLI API requests bhej kar Docker Daemon se baat karta hai. Doosre tools bhi Docker API use kar sakte hain.

**Analogy:** Waiter aur kitchen ke darmiyan order slip ya communication system. Is se request sahi format mein aage jati hai.

**Easy point:** CLI command likhne ka tool hai; API woh interface hai jiske zariye request Docker Engine tak pohanchti hai.

## 4. dockerd (Docker Daemon)

**Meaning:** `dockerd` Docker ka background service/process hai. Ye Docker API requests receive karta hai aur images, containers, networks aur volumes ko manage karta hai. Zaroorat par ye containerd se kaam karwata hai.

**Analogy:** Restaurant ka manager. Manager order samajhta hai, kaam organize karta hai aur ensure karta hai ke order prepare ho.

## 5. containerd

**Meaning:** containerd ek container runtime service hai. Ye container lifecycle manage karta hai, jaise container setup karna aur start/stop karna. Docker Daemon isay container-related kaam deta hai.

**Analogy:** Restaurant ka operations supervisor jo manager se order lekar kitchen ke workers ko kaam assign karta hai aur process manage karta hai.

**Easy point:** dockerd Docker ke overall kaam manage karta hai; containerd containers ki lifecycle manage karne par focus karta hai.

## 6. runc

**Meaning:** `runc` low-level container runtime hai. Ye OCI standards ke mutabiq container ko actually start karta hai. Ye Linux kernel features, jaise namespaces aur cgroups, use karta hai.

**Analogy:** Kitchen ka chef jo actual cooking karta hai. Manager aur supervisor planning karte hain, lekin chef actual kaam karta hai.

**Easy point:** runc container process ko start karta hai. Container start hone ke baad runc aam tor par continuously manager ki tarah nahi chalta.

## 7. Docker Network

**Meaning:** Docker Network containers ko aapas mein aur zaroorat ke mutabiq outside network se communicate karne deta hai.

**Analogy:** Restaurant ke andar raaste aur communication system. Inke zariye kitchen, counter aur delivery area ek doosre tak pohanch sakte hain.

**Example:** Agar website container aur database container ek Docker network par hon, to website container database se network ke through connect kar sakta hai.

**Common network types:**
- **bridge:** Same Docker host par containers ko connect karne ke liye common default network type.
- **host:** Container host machine ka network use karta hai; isolation kam hoti hai.
- **none:** Container ko normal network connectivity nahi di jati.
- **overlay:** Multiple Docker hosts par containers ko network se connect karne ke liye, aam tor par Swarm setups mein.

**Useful commands:**

```bash
docker network ls
docker network create mynetwork
docker network inspect mynetwork
docker network connect mynetwork mycontainer
docker network disconnect mynetwork mycontainer
docker network rm mynetwork
```

## Complete Flow – `docker run nginx`

1. **You:** Terminal mein `docker run nginx` command likhte hain.
2. **Docker CLI:** Command ko Docker API request mein bhejta hai.
3. **Docker API:** Request dockerd tak pohanchti hai.
4. **dockerd:** Request process karta hai aur container-related kaam containerd ko deta hai.
5. **containerd:** Container ki lifecycle aur setup manage karta hai.
6. **runc:** Container process ko start karta hai.
7. **Docker Network:** Container ko configured network se connect karne mein madad karta hai.

Note: Image agar local machine par na ho, to Docker image registry (jaise Docker Hub) se image pull kar sakta hai. Actual steps configuration aur Docker version ke mutabiq kuch different ho sakte hain.

## Quick Revision Table

| Component | Simple meaning |
|---|---|
| You | Docker use karne wala person |
| Docker CLI | Commands type/send karne ka tool |
| Docker API | CLI/tools aur Docker Daemon ke darmiyan interface |
| dockerd | Docker ka main background daemon |
| containerd | Container lifecycle manage karta hai |
| runc | Container process ko actually start karta hai |
| Docker Network | Containers ko communicate karwata hai |

## Important Difference

- **CLI:** Aap command kahan likhte hain.
- **API:** Request kis interface se Docker Daemon tak jati hai.
- **dockerd:** Docker ke overall resources aur operations manage karta hai.
- **containerd:** Container lifecycle manage karta hai.
- **runc:** Container process ko start karta hai.
- **Docker Network:** Containers ke darmiyan network communication provide karta hai.

## Practice Questions

1. Docker CLI ka kaam kya hai?
2. Docker API kis liye use hoti hai?
3. dockerd aur containerd mein kya difference hai?
4. runc ka main kaam kya hai?
5. Docker Network kyun use karte hain?

**One-line summary:** User command deta hai → CLI API ke through request bhejta hai → dockerd manage karta hai → containerd lifecycle handle karta hai → runc container start karta hai → Docker Network containers ko communicate karwata hai.
