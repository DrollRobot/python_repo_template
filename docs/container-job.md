# Container job

With the `container_job` feature on, a project can run its package as one or
more scheduled Azure Container Apps jobs. The feature ships the image build
(`Dockerfile`), its workflow (`.github/workflows/image.yml`), and
`container_deploy/container_job.py`, which creates the jobs and everything they
need.

A repo builds one image. Every job runs that image, with its own schedule,
arguments and identity, so a repo with several jobs gives its console script a
subcommand per job and names the subcommand in each job's arguments.

## 1. Check the package can run unattended

In a container, nobody answers prompts. Check that the package:

- Resolves its settings with no `config.toml`: from defaults, or from
  environment variables set on the job (the `[job.env]` table under its
  `[[job]]` in the config file). See [Config system](config-system.md).
- Reads secrets through the job's managed identity: the Key Vault backend's
  `DefaultAzureCredential` picks the identity from an `AZURE_CLIENT_ID`
  variable on the job.
- Logs to the console. Log Analytics keeps the output; the package needs no log
  file.
- Never prompts or opens a browser.
- Imports every module on `<entrypoint> --help`: that is the image's smoke
  test. With a subcommand per job, import each subcommand's module where the
  console script starts, not inside the subcommand, so the test covers them
  all.

## 2. Create the jobs

Copy `container_deploy/container_job.example.toml` to
`container_deploy/container_job.toml`, fill it in, and commit it: the file is
the whole description of the repo's jobs, so it belongs with the code. It holds
your environment's names (subscription, vault, secret names, alert email), so
to keep them out of git, copy it to `.local/container_deploy/container_job.toml`
instead. The script reads the committed file when there is one, and the
`.local` one otherwise.

Run the setup with an account that can grant roles:

```bash
uv run container_deploy/container_job.py --dry-run
uv run container_deploy/container_job.py
```

The file has one `[[job]]` table per job and one `[[identity]]` table per
identity the jobs run as. An identity reads exactly the Key Vault secrets its
table lists. Give every job its own identity, unless jobs need the very same
access: those can name the same one.

The script creates whatever is missing (the shared resources, the identities
and their roles, the jobs, the repo variables, a failed-run alert per job) and
updates whatever differs from the file. To change a setting or add a job
later, edit the file and run it again.

## 3. Storage for job output

A job's disk is deleted when its run ends. A job that writes files, such as a
report, needs somewhere to keep them. The optional `[storage]` table creates a
storage account for the repo, and its blob containers.

- List every container under `[storage].blob_containers`. Then list each one
  under `blob_containers` in the `[[identity]]` table of the job that writes
  to it.
- A container belongs to one identity, so a job can't add files to another
  job's container.
- The identities write with a custom role, `Storage Blob Data Creator
  (<resource group>)`. It allows creating a new file and nothing else. A job
  can't read, overwrite or delete a file, not even its own.
- The role is defined once per resource group, and every repo whose jobs run
  there uses it. Azure requires a custom role's name to be unique in the Entra
  tenant. So two subscriptions in one tenant can't both use storage from
  resource groups of the same name: the second run fails when it creates the
  role.
- The account accepts only Entra sign-ins. Shared key access and anonymous
  reads are off.
- Each file is deleted `retention_days` after it is written. A deleted file or
  container can be restored for 30 days.
- The script never removes a storage account or a container, since that would
  delete its files. It reports one that the file no longer lists. Delete it
  yourself once its files are no longer needed.

The script never sets the account's firewall. The account accepts connections
from any network, because the jobs don't run on a virtual network and reach it
at its public address. Every request still needs an Entra sign-in that holds a
role on the container.

To upload a file, the package signs in as the job's managed identity, the same
way it reads secrets (see step 1). Give the job its container's URL in
`[job.env]`, and upload with the `azure-storage-blob` and `azure-identity`
packages. Give each file a new name, such as one with the date in it: the role
can't overwrite a file.

## 4. Dropping a job

Delete its `[[job]]` table, and its `[[identity]]` table if no other job runs
as it, then run the script again. It removes the job, its alert rule, and the
identity with every role the identity holds. Its blob container and the files
in it stay.

The resource group is shared with other repos' jobs. The script tells this
repo's resources from theirs by an Azure resource tag,
`container-job-repository`, which it sets to the repo's name on every job,
alert rule and identity it manages. It removes only resources that carry this
repo's tag, and it stops when a name in the file belongs to a resource with
another repo's tag.

## 5. The shared registry

The registry is shared with other repos' jobs too. Each repo's image has its
own name in it, the GitHub repo's name, and every registry role the script
grants reaches that image name alone: the jobs' identities can pull this
repo's image, the CI identity can push it, and neither can touch another
repo's. So one repo's CI can't replace the image another repo's jobs run.
GitHub repos that share a registry need different names, since the image name
leaves out the repo's owner.

Azure limits a role to one image name only in a registry whose role assignment
mode is "RBAC Registry + ABAC Repository Permissions". A registry the script
creates is in that mode. The script stops at an existing registry in the other
mode. To switch one:

1. Run `az acr update --name <registry> --resource-group <resource group>
   --role-assignment-mode rbac-abac`.
2. Run the script in every repo that uses the registry.

## 6. How the image gets there

The first jobs start on Microsoft's quickstart image. Each push to `main` then
builds the package's image, publishes it, and points every job at it. A job
added later starts on the image the others already run. A scheduled run also
rebuilds `main` weekly on a freshly pulled base image; the cron in `image.yml`
sets how often.

The workflow points the jobs at the image by its hash (digest), so a job runs
exactly the image the workflow built and tested. The image tags it also
publishes, the package's version and the commit, are for people looking an
image up: an image tag can be moved to another image later, and a hash can't.
