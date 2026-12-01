# Console

![Workflow](https://github.com/Mnimqa/minio-admin-console/actions/workflows/release.yml/badge.svg) ![license](https://img.shields.io/badge/license-AGPL%20V3-blue) ![release](https://img.shields.io/github/v/release/Mnimqa/minio-admin-console?label=release) ![downloads](https://img.shields.io/github/downloads/Mnimqa/minio-admin-console/total?label=Release%20Downloads) ![ghcr](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fghcr-badge.elias.eu.org%2Fapi%2Fmnimqa%2Fminio-admin-console%2Fminio-admin-console&query=downloadCount&logo=refinedgithub&label=ghcr.io%20Container%20Pulls&color=9E95B7)

Console is a graphical admin management browser user interface for [MinIO® Server](https://github.com/minio/minio).

> [!NOTE]
> This is a maintained fork of [georgmangold/console](https://github.com/georgmangold/console) (itself a fork of the old [MinIO Console](https://github.com/minio/object-browser)), and therefore it incorporates MinIO® source code. The fork carries fixes and security updates on top of upstream releases; see [Fork changes](#fork-changes).

> [!IMPORTANT]
> **MINIO** is a registered trademark of the MinIO Corporation. Consequently, this project is not affiliated with or endorsed by the MinIO Corporation.

| Login                                    | Metrics                                             | Object Browser                         |
|------------------------------------------|-----------------------------------------------------|----------------------------------------|
| ![Login](images/1_login.png)             | ![Metrics](images/2_metrics.png)                    | ![Object Browser](images/3_bucket.png) |
| ![Performance](images/4_performance.png) | ![CommandInterface](images/5_command_interface.png) |                                        |
| **Performance/ Speedtest**               | **<kbd>Ctrl</kbd>/<kbd>Strg</kbd> + <kbd>k</kbd>**  |                                        |

**Table of Contents**

- [Install](#install)
  - [Docker](#docker)
  - [Build from source](#build-from-source)
- [Setup](#setup)
- [Start Console service](#start-console-service)
- [Fork changes](#fork-changes)
- [Versioning and releases](#versioning-and-releases)
- [Documentation](#documentation)
- [License](#license)

## Install

### Docker

Published images: [GitHub Packages](https://github.com/Mnimqa/minio-admin-console/pkgs/container/minio-admin-console)

```
docker pull ghcr.io/mnimqa/minio-admin-console:latest
```

> [!NOTE]
> Release `v1.9.1-1` was published before the repository rename and lives under the old package name: `ghcr.io/mnimqa/console:v1.9.1-1`. Releases from `v1.9.1-2` on use `ghcr.io/mnimqa/minio-admin-console`.

Run it, replacing `YOUR_MINIO_SERVER_URL` with your own MinIO Server URL:

```
docker run -p 127.0.0.1:9090:9090 -e CONSOLE_MINIO_SERVER=https://YOUR_MINIO_SERVER_URL ghcr.io/mnimqa/minio-admin-console
```

> [!NOTE]
> If you have changed the region on your MinIO Server from the default `us-east-1` you need to set the Environment Variable `CONSOLE_MINIO_REGION=` as well.

### Build from source

> [!NOTE]
> You will need a working Go environment. Therefore, please follow [How to install Go](https://golang.org/doc/install).
> Minimum version required is ![GitHub go.mod Go version](https://img.shields.io/github/go-mod/go-version/Mnimqa/minio-admin-console)

```
git clone https://github.com/Mnimqa/minio-admin-console.git
cd console
docker build -t console .
```

Refer to [DEVELOPMENT.md](DEVELOPMENT.md) and [CONTRIBUTING.md](CONTRIBUTING.md) for more information on how to build this project.

## Setup

All `console` needs is a MinIO user with admin privileges and URL pointing to your MinIO deployment.

> [!NOTE]
> We don't recommend using MinIO's Root Admin Credentials

### 1. Create a user `console` using `mc`

```bash
mc admin user add myminio/
Enter Access Key: console
Enter Secret Key: xxxxxxxx
```

### 2. Create a policy for `console` with admin access to all resources (for testing)

```sh
cat > admin.json << EOF
{
	"Version": "2012-10-17",
	"Statement": [{
			"Action": [
				"admin:*"
			],
			"Effect": "Allow",
			"Sid": ""
		},
		{
			"Action": [
                "s3:*"
			],
			"Effect": "Allow",
			"Resource": [
				"arn:aws:s3:::*"
			],
			"Sid": ""
		}
	]
}
EOF
```

```sh
mc admin policy create myminio/ consoleAdmin admin.json
```

### 3. Set the policy for the new `console` user

```sh
mc admin policy attach myminio consoleAdmin --user=console
```

> [!NOTE]
> Additionally, you can create policies to limit the privileges for other `console` users, for example, if you
> want the user to only have access to dashboard, buckets, notifications and watch page, the policy should look like
> this:
> ```json
> {
>   "Version": "2012-10-17",
>   "Statement": [
>     {
>       "Action": [
> 	"admin:ServerInfo"
>       ],
>       "Effect": "Allow",
>       "Sid": ""
>     },
>     {
>       "Action": [
> 	"s3:ListenBucketNotification",
> 	"s3:PutBucketNotification",
> 	"s3:GetBucketNotification",
> 	"s3:ListMultipartUploadParts",
> 	"s3:ListBucketMultipartUploads",
> 	"s3:ListBucket",
> 	"s3:HeadBucket",
> 	"s3:GetObject",
> 	"s3:GetBucketLocation",
> 	"s3:AbortMultipartUpload",
> 	"s3:CreateBucket",
> 	"s3:PutObject",
> 	"s3:DeleteObject",
> 	"s3:DeleteBucket",
> 	"s3:PutBucketPolicy",
> 	"s3:DeleteBucketPolicy",
> 	"s3:GetBucketPolicy"
>       ],
>       "Effect": "Allow",
>       "Resource": [
> 	"arn:aws:s3:::*"
>       ],
>       "Sid": ""
>     }
>   ]
> }
> ```

## Start Console service

Before running console service, following environment settings must be supplied:

```sh
# MinIO Endpoint
export CONSOLE_MINIO_SERVER=http://localhost:9000
```

Now start the console service:

```
./console server
2021-01-19 02:36:08.893735 I | 2021/01/19 02:36:08 server.go:129: Serving console at http://localhost:9090
```

By default `console` runs on port `9090` this can be changed with `--port` of your choice.

> [!NOTE]
> If you have changed the region on your MinIO Server from the default `us-east-1` you need to set the Environment Variable `CONSOLE_MINIO_REGION=` as well.

## Fork changes

On top of upstream this fork carries:

- **Bucket quota compatibility fix.** Saving a quota from the console now writes both the deprecated `quota` and the current `size` fields. Community MinIO servers export `minio_bucket_quota_total_bytes` from the deprecated field only, and older `mc` clients read only that field; with the fix, quotas saved from the UI keep their Prometheus metric and show correctly in `mc`, while enforcement is unchanged.
- **Security updates.** Vulnerable Go dependencies bumped (grpc, golang.org/x/crypto, x/net, x/text, klauspost/compress, prometheus) and the build toolchain updated; the published image scans clean with Trivy (0 findings at the time of release).

## Versioning and releases

Release tags follow `v<upstream-base>-<fork-revision>`, e.g. `v1.9.1-1` is the first fork revision on top of upstream `v1.9.1`. Pushing a tag builds the console image via GitHub Actions, publishes it to GHCR with the release tag and `latest`, and creates a GitHub release linking the image.

## Documentation

See [documentation](docs/README.md) and [FAQ](docs/README.md#faq) for more information.

## License

Console is licensed under the [GNU AGPLv3](LICENSE).

## Star History

<picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Mnimqa/minio-admin-console&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Mnimqa/minio-admin-console&type=date&legend=top-left" />
   <img alt="Console Star History Chart" src="https://api.star-history.com/svg?repos=Mnimqa/minio-admin-console&type=date&legend=top-left" />
 </picture>
