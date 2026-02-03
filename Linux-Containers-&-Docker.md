### The problem: It works on my machine

* Concept: Software dependencies vary across environments (Dev, QA, Prod)
* Context: A developer hands a laptop to a server admin because the code works locally but fails in production
* Solution: Containerization packages code + dependencies (libs, binaries, config) together into a single unit


* Key point: Containers share the host OS kernel; VMs require a full OS stack for every instance.


### The power of containers: Real-World applications\
* Microservices: Breaking monoliths into independent services (Netflix, Uber)
* Orchestration: Managing thousands of containers automatically (Kubernetes)
* CI/CD Pipeline: Ephemeral build environments that vanish after testing (Jenkins)
* AI/ML Packaging complex Python/CUDA dependencies.

### Key Terminology: Image vs Container

**Image **
* Read-only template
* Built from immutable layers

**Container (The object/Cookie):**
* Runnable instance
* You can run multiple instances from one image
* If you delete a container, the image remains

### The DockerWorkflow
1. Code: Write app and Dockerfile
2. Build: Compile Dockerfile into an image
3. Run: Execute Image as a container
4. Push/Pull: Share images via registries

Introduction to Docker Compose
Problem: Complex apps (Fronted + Backend + DB) require manual linking and long commands

Solution: Docker Compose
* Define multi-container apps in a single file
* Manage the stack with one command
* Automatically creates shared networks