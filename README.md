# Coming soon

A responsive, single-page launch countdown served by Nginx. The repository also includes Docker, Jenkins, Ansible, Kubernetes, and Terraform files for building and deploying the page to AWS EKS.

## The page

The site is a static `index.html` file. It shows a countdown to **January 15, 2027 at 09:00 in the visitor's local time**, then changes the heading to “We’re live.” Update the `LAUNCH` date in `index.html` to change the launch time. The page also includes placeholder brand and email details (`Your Brand` and `hello@example.com`) that should be customized before launch.

## Run locally

Serve the page directly with Python:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

To build and run the Nginx container instead:

```sh
docker build -t comingsoon:local .
docker run --rm -p 8080:80 comingsoon:local
```

Then open <http://localhost:8080>.

## Deployment overview

The Jenkins pipeline in `Jenkinsfile` builds and pushes the image `moaaz65/comingsoon:1`, creates an EKS cluster named `comingsoon-cluster` in `us-east-1`, and applies the Kubernetes manifests in the `comingsoon` namespace. The service is a `LoadBalancer`, so AWS provisions an external load balancer for the page.

**Every pipeline run deletes the existing `comingsoon-cluster` before creating it again.** This causes downtime and removes the cluster's Kubernetes resources. Confirm the cluster name and region before running the pipeline, and avoid using it for a cluster containing workloads or data you need to keep.

### Jenkins setup

The Jenkins agent needs Docker, Ansible, `eksctl`, AWS CLI, and `kubectl`, plus permission to create and delete EKS clusters and manage their AWS resources. Set its AWS CLI default region to `us-east-1`; the pipeline specifies that region when creating the cluster but relies on the default region when updating kubeconfig. Configure these Jenkins credentials with the IDs expected by the pipeline:

- `dockerhub`: Docker Hub username and password.
- `aws`: AWS access key and secret key.

The agent also needs an Ansible inventory containing the `server_host` group if you use `playbook1.yml` to install Minikube, `kubectl`, and `eksctl`. The deployment pipeline itself invokes `playbook2.yml` on the Jenkins agent (`localhost`); that playbook builds and pushes the image, then runs it locally on port 80.

The pipeline's namespace and deployment manifests are applied from `k8s/`. The deployment runs two replicas using the image `moaaz65/comingsoon:1`. If you change the image repository or tag, update both `playbook2.yml` and `k8s/deployment.yml`.

## AWS host with Terraform

The `terraform/` directory defines an EC2 server and imports an existing VPC, public subnet, and security group using the IDs supplied as variables. The EC2 instance uses a custom AMI identified by `snapshot_id`; Terraform prints its public IP as `server_public_ip`.

From the `terraform/` directory, initialize and apply the configuration:

```sh
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

Supply values for the variables declared in `variable.tf`, for example through a local, untracked `terraform.tfvars` file. The configuration includes network and resource IDs, an AMI ID, a key pair, CIDR ranges, an availability zone, and an instance type. Keep credentials and environment-specific values out of version control. Review the Terraform plan before applying it, especially when importing existing resources.

## Repository map

- `index.html` — countdown page and launch-time configuration.
- `Dockerfile` — packages the page in the Nginx image.
- `Jenkinsfile` — image publishing and EKS deployment pipeline.
- `playbook1.yml` — installs Kubernetes tooling on the `server_host` Ansible group.
- `playbook2.yml` — builds, pushes, and runs the Docker image on the Jenkins agent.
- `k8s/deployment.yml` — two-replica application deployment.
- `k8s/service.yml` — AWS-facing `LoadBalancer` service.
- `terraform/` — AWS provider, EC2/VPC resources, variables, and output.
