# GitHub Actions: run a job on a specific runner

In GitHub Actions, the machines that execute jobs are called **runners**. They are either **GitHub-hosted** or **self-hosted**, and each job picks one with `runs-on`.

Run on a GitHub-hosted runner:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hi, I'm running on a GitHub-hosted runner!"
```

Self-hosted runners get the label `self-hosted` by default, plus one for the operating system and one for the architecture. To send a job to a specific machine, add a **custom label** to that runner (here, `gpu`) and list it in `runs-on`:

```yaml
jobs:
  train:
    runs-on: [self-hosted, linux, x64, gpu]
    steps:
      - run: echo "Hi, I'm running on a self-hosted runner!"
```

If you list several labels, the runner must have **all** of them. You can also target a **runner group** with `runs-on.group`, alone or combined with `runs-on.labels`.

📖 Docs: [Choosing the runner for a job](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job) · [Using self-hosted runners in a workflow](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/use-in-a-workflow)

[⬅ Back to Infraverse](../../README.md#cicd)
