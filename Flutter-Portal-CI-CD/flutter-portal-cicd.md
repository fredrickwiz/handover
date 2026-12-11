## CI/CD from Bitbucket Pipelines to an Ubuntu VM

### Part A: Prepare the Ubuntu VM
1. Create a deploy user (i.e sabuilder)
```bash
sudo adduser sabuilder
```

2. Generate an SSH key for that user. The VM will use it to pull the repo changes from Bitbucket.
```bash
su sabuilder
ssh-keygen -t rsa -b 4096   # or ed25519; press Enter for defaults
cat ~/.ssh/id_rsa.pub
```

Copy the output

### Part B: Let the VM pull from Bitbucket (Access Key)

3. In Bitbucket, go to Repository settings → Security → Access keys → Add key.


4. Set a label such as Test Server `sabuilder` user SSH `id_rsa.pub` key, paste the VM's `id_rsa.pub`, and click `Add SSH key`. These keys are read-only, which is all a pull needs.

![access keys](./access_keys.png)


### Part C: Let Pipelines log in to the VM (Pipelines SSH key)

5. Go to Repository settings → Pipelines → General and turn on Enable Pipelines.

![enable pipelines](./enable_pipelines.png)

6. Go to Pipelines → SSH Keys. Click Generate keys (or paste your own). The private key stays hidden in Bitbucket, and the public key is displayed.

![generate ssh keys](./generate_ssh_keys.png)

7. Click Copy public key, then on the VM as `sabuilder`:
```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys     # paste on a new line, with a comment like "# web_unit_trust repo public key"
chmod 600 ~/.ssh/authorized_keys
```

8. On the same SSH Keys page, under `Known hosts`, enter the VM's address (include the port if it isn't 22, e.g. 46.101.134.84:7885), click `Fetch`, then `Add host`. Without this, the pipeline fails on host verification.


### Part D: Variables

9. Go to Pipelines → Deployments and add an environment (e.g. test, kura-test). Under Variables, add:

| Name                | Example           | Secured? |
| ------------------- | ----------------- | -------- |
| `ssh_user`          | `sabuilder`       | no       |
| `ssh_server`        | VM IP or hostname | no       |
| `ssh_port`          | VM SSH Port       | yes      |
| `DEPLOYMENT_BRANCH` | branch_name       | no       |

![adding environment variables](./adding_environment_variables.png)

Use `Repository variables` for values shared across all environments (e.g. SMTP settings). Tick Secured for anything sensitive. Secured values are masked and can't be read back.

| Name              | Value                                                                   | Secured? |
| ----------------- | ----------------------------------------------------------------------- | -------- |
| `SMTP_USERNAME`   | `sabuilder`                                                             | no       |
| `SMTP_PASSWORD`   | **********                                                              | yes      |
| `SMTP_HOST`       | smtp.gmail.com                                                          | no       |
| `EMAIL_FROM`      | infrastructure@wizglobal.co.ke                                          | no       |
| `EMAIL_TO`        | gaseema@wizglobal.co.ke, dennis@wizglobal.co.ke, kelvin@wizglobal.co.ke | no       |

![repository variables](./repository_variables.png)

### Part E: Create `bitbucket-pipelines.yml`

10. Add this file to the repo root and commit it. It's a cleaned-up version of yours:

```yaml
definitions:
  steps:
    - step: &deploy
        name: Deploy to UAT VM
        size: 4x
        runtime:
          cloud:
            atlassian-ip-ranges: true
        max-time: 6
        script:
          - pipe: atlassian/ssh-run:0.8.1
            variables:
              SSH_USER: $ssh_user
              SERVER: $ssh_server
              PORT: $ssh_port
              SSH_KEY: $SSH_KEY
              SSH_ARGS: '-o ConnectTimeout=15'
              COMMAND: >
                ssh-keygen -F bitbucket.org || ssh-keyscan -t rsa bitbucket.org >> ~/.ssh/known_hosts &&
                cd /var/www/html/web_unit_trust &&
                git config --global --add safe.directory /var/www/html/web_unit_trust &&
                git fetch --all &&
                git checkout -B $DEPLOYMENT_BRANCH origin/$DEPLOYMENT_BRANCH &&
                sudo chown -R sabuilder:www-data /var/www/html/web_unit_trust &&
                sudo nginx -s reload

    - step: &notify
        name: Send success email
        script:
          - |
            case "$BITBUCKET_BRANCH" in
              main)       export DEPLOY_ENV="Test" ;;
              kura)       export DEPLOY_ENV="kura-test" ;;
              gt)         export DEPLOY_ENV="globetec-test" ;;
              wiz_portal) export DEPLOY_ENV="wiz-portal" ;;
              *)          export DEPLOY_ENV="$BITBUCKET_BRANCH" ;;
            esac
            SHORT_SHA=$(echo "$BITBUCKET_COMMIT" | cut -c1-7)
            COMMIT_MSG=$(git log -1 --pretty=%s | sed 's/&/\&amp;/g; s/</\&lt;/g; s/>/\&gt;/g')
            COMMIT_AUTHOR=$(git log -1 --pretty=%an)
            export EMAIL_SUBJECT="✅ Deployed to $DEPLOY_ENV: $BITBUCKET_REPO_SLUG #$BITBUCKET_BUILD_NUMBER"
            cat > email.html <<EOF
            <div style="font-family:Arial,Helvetica,sans-serif;max-width:560px;border:1px solid #e1e4e8;border-radius:8px;overflow:hidden">
              <div style="background:#2e7d32;color:#ffffff;padding:18px 22px">
                <div style="font-size:20px;font-weight:bold">✅ Deployment succeeded</div>
                <div style="font-size:14px;margin-top:4px">$BITBUCKET_REPO_SLUG &middot; $DEPLOY_ENV</div>
              </div>
              <table style="width:100%;border-collapse:collapse;font-size:14px;color:#24292e">
                <tr><td style="padding:10px 22px;color:#6a737d;width:110px">Environment</td><td style="padding:10px 22px"><b>$DEPLOY_ENV</b></td></tr>
                <tr style="background:#f6f8fa"><td style="padding:10px 22px;color:#6a737d">Branch</td><td style="padding:10px 22px">$BITBUCKET_BRANCH</td></tr>
                <tr><td style="padding:10px 22px;color:#6a737d">Commit</td><td style="padding:10px 22px"><code>$SHORT_SHA</code> by $COMMIT_AUTHOR</td></tr>
                <tr style="background:#f6f8fa"><td style="padding:10px 22px;color:#6a737d">Message</td><td style="padding:10px 22px">$COMMIT_MSG</td></tr>
                <tr><td style="padding:10px 22px;color:#6a737d">Build</td><td style="padding:10px 22px">#$BITBUCKET_BUILD_NUMBER</td></tr>
              </table>
              <div style="padding:16px 22px">
                <a href="https://bitbucket.org/$BITBUCKET_REPO_FULL_NAME/pipelines/results/$BITBUCKET_BUILD_NUMBER" style="background:#0052cc;color:#ffffff;text-decoration:none;padding:10px 18px;border-radius:4px;font-size:14px;display:inline-block">View pipeline</a>
                <a href="https://bitbucket.org/$BITBUCKET_REPO_FULL_NAME/commits/$BITBUCKET_COMMIT" style="color:#0052cc;text-decoration:none;font-size:14px;margin-left:14px">View commit</a>
              </div>
            </div>
            EOF
          - pipe: atlassian/email-notify:0.13.2
            variables:
              USERNAME: $SMTP_USERNAME
              PASSWORD: $SMTP_PASSWORD
              FROM: $EMAIL_FROM
              TO: $EMAIL_TO
              HOST: $SMTP_HOST
              PORT: '587'
              SUBJECT: $EMAIL_SUBJECT
              BODY_PLAIN: 'Deployment succeeded. Environment: $DEPLOY_ENV. Repo: $BITBUCKET_REPO_FULL_NAME. Branch: $BITBUCKET_BRANCH. Build: https://bitbucket.org/$BITBUCKET_REPO_FULL_NAME/pipelines/results/$BITBUCKET_BUILD_NUMBER'
              BODY_HTML: email.html

pipelines:
  branches:
    main:
      - step:
          <<: *deploy
          name: Deploy to Wizglobal Test VM
          deployment: test
      - step: *notify
    # cpf:
    #   - step:
    #       <<: *deploy
    #       deployment: cpf
    #   - step: *notify
    gt:
      - step:
          <<: *deploy
          deployment: globetec-test
      - step: *notify
    kura:
      - step:
          <<: *deploy
          deployment: kura-test
      - step: *notify
    wiz_portal:
      - step:
          <<: *deploy
          deployment: wiz-portal
      - step: *notify

```

![bitbucket pipelines](./bitbucket-pipelines.png)

What it does: on every push to `branch_name`, Pipelines SSHes into the VM, clones the repo if it doesn't exist yet, then fetches and hard-resets to `origin/branch_name`.


### Part F: Test it

11. Push a small commit to `branch_name`.

12. Open `Pipelines` in the repo sidebar and watch the run. A green tick means the VM now has the latest code.

13. if it fails, check the log:
- `Host key verification failed` → Step 9 (known hosts, check the port).
- `Permission denied (publickey)` → Step 8 (Pipelines public key not in `authorized_keys`, or wrong file permissions).
- `Permission denied` on git clone/pull → Step 5 (VM's key not added as an Access key).
- `Permission denied` writing to `/var/www/...` → Step 2 (ownership).