# Migrating a Bitbucket repository to GitHub

Before GitHub was acquired by Microsoft, Bitbucket was a great alternative for free-tier users. I moved from GitHub to Bitbucket largely because of Bitbucket's attractive free individual plan. 

Following Macrohard's acquisition, GitHub expanded considerably beyond repository hosting, adding capabilities such as GitHub Actions, cloud development, and security tools. Later, GitHub Copilot helped kick off the explosion of generative AI coding with seamless integration directly into developers' IDE workflows. 

[GitHub](https://github.com) has built its ecosystem around repositories, while [Bitbucket](https://bitbucket.org) has become tightly integrated with Atlassian's broader ecosystem. For many development workflows, [GitHub](https://github.com) + [Linear](https://linear.app) provides a compelling alternative to the Atlassian stack. GitHub is once again the better fit unless there is a strong reason to remain within the [Atlassian ecosystem](https://www.atlassian.com). It is time to move back. I may still miss [Sourcetree](https://www.sourcetreeapp.com), which does not have first-class GitHub integration but works well with GitHub repositories. 

Looking forward, new alternatives may also be worth exploring, particularly platforms such as [Cursor Origin](https://cursor.com/origin) that are designed around AI agents. However, they still need to demonstrate that they can reliably handle data and operations at GitHub [scale](https://cursor.com/blog/git-at-any-scale). Much respect for the [engineering](https://github.blog/engineering/the-technology-behind-githubs-new-code-search/) behind [GitHub's](https://github.blog/engineering/a-brief-history-of-code-search-at-github/) remarkable [scale](https://github.blog/open-source/scaling-monorepo-maintenance/).

<!-- [Anthropic Scion](https://www.anthropic.com/research/redesigning-source-control) -->
<!-- [Entire](https://entire.com/blog/the-git-forge-for-agent-human-collaboration) -->
<!-- [OpenAI Pando](https://openai.com/index/scaling-git-at-openai) -->
<!-- [Pierre](https://openai.com/index/openai-to-acquire-pierre) -->
<!-- [Cloudflare Artifacts](https://blog.cloudflare.com/artifacts-git-for-agents-beta/) -->
<!-- [Netlify](https://www.netlify.com/blog/how-we-built-git-storage-for-millions/) -->
<!-- [East River Source Control](https://ersc.io/blog/what-comes-after-git/) -->

<!-- [Google Piper](https://cacm.acm.org/research/why-google-stores-billions-of-lines-of-code-in-a-single-repository/)  -->
<!-- [Meta Sapling](https://sapling-scm.com/) -->
<!-- [Jujutsu](https://github.com/jj-vcs/jj) -->
<!-- [Archil](https://archil.com) -->
<!-- [Zed Delta](https://delta.dev/blog/future-of-version-control) -->
<!-- [Tangled](https://tangled.org/blog/intro/)  -->



## Migration steps

Assume the source repository is hosted under a Bitbucket account/workspace/repository named `username`/`workspace`/`repo`. The repository will be migrated to `username`/`repo` on GitHub. The overall migration workflow is as follows:

```text
Bitbucket repo
       ↓
local bare clone
       ↓
empty GitHub repo
       ↓
git push --mirror
       ↓
verify the branches
       ↓
remove local clone
```

1. [Create an Atlassian API token](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/).

2. Make a fresh bare clone of the source Bitbucket repository in a local directory. The Bitbucket (Atlassian) API token will be needed when prompted for credentials.

    ```bash
    git clone --bare https://username@bitbucket.org/workspace/repo.git
    cd repo.git
    ```

3. (Optional) Replace old deactivated university email address with a GitHub account associated email using [git filter-repo](https://github.com/newren/git-filter-repo).

    ```bash
    # Identify historical emails
    git log --all --format='%an <%ae>' | sort -u
    # Rewrite personal email address
    git filter-repo --email-callback 'return b"aaaa@bbbb.edu" if email == b"xxxx@yyyy.zzz" else email'
    ```

4. Authenticate GitHub CLI `gh auth login` or [create a GitHub personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).

5. Create a new destination repository on GitHub.

    ```bash
    cd ..
    # Create a private repository (use --public instead for a public repository)
    gh repo create username/repo --private
    ```

6. Push the locally cloned repository to GitHub. Authenticate using either the authenticated gh or the GitHub personal access token when prompted for credentials.

    ```bash
    $ cd repo.git
    $ git push --force --mirror https://github.com/username/repo.git
    ```

7. Migrate Bitbucket Pipelines to GitHub Actions using [GitHub Actions Importer](https://docs.github.com/en/actions/tutorials/migrate-to-github-actions/automated-migrations/bitbucket-pipelines-migration), if needed.

8. Verify the migration.

    ```bash
    git ls-remote https://github.com/username/repo.git
    ```

9. Clean up the local clone.

    ```bash
    cd ..
    rm -rf repo.git
    ```


