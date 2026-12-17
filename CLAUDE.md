# CLAUDE.md

This repository publishes the licence texts under which MBSE Consulting supplies its software. It is
public and contains no code. GitHub Pages serves `main` at `https://licenses.mbseconsulting.com/`:
`README.md` becomes the home page, `software/` is served at the path each file occupies, and
`_config.yml` keeps this file off the site. Keep anything internal out of the repository.

## A published version is immutable

Never edit a published file under `software/`, not for a typographical fix and not for a
clarification. Delivered material carries the URL in its file headers, and Section 3.4 of the
licence binds each recipient to the version supplied. Treat any request to fix or update a licence
as a request for a new version, and say so before editing anything.

## Publishing a new version

1. Pick `MAJOR.MINOR`: minor clarifies wording without changing any party's rights or obligations;
   major changes them.
2. Copy `software/<previous>.txt` and `software/<previous>-header.txt` to the new version, and edit
   only the new files: version and date (banner and appendix notice), identifier
   `LicenseRef-mbseconsulting-software-<new>`, and the canonical URL (twice in the text, once in the
   notice).
3. Keep the format: 79 columns, 3-space body indent, banner centred on column 35, ASCII only, final
   newline. The published page reproduces whitespace exactly.
4. Confirm the notice matches the appendix (empty output means they agree):

   ```shell
   diff <(sed -n '/Copyright $YEAR/,$p' software/<new>.txt | sed 's/^ *//' | sed '/^$/d') \
        <(sed 's/^ *//' software/<new>-header.txt | sed '/^$/d')
   ```

5. Add a row to the README table and keep every earlier row.

## Contributing

`main` accepts no direct pushes; force-push and deletion are blocked, and squash is the only merge
method. Every change goes through a pull request, which an owner may merge without a second review:

```shell
git switch -c <type>/<short-description>
git push -u origin HEAD
gh pr create --fill
gh pr merge --squash --delete-branch
```

## Verifying a deployment

```shell
curl -sI https://licenses.mbseconsulting.com/software/1.0.txt | head -3       # text/plain; charset=utf-8
curl -s https://licenses.mbseconsulting.com/software/1.0.txt | diff - software/1.0.txt
gh api repos/mbseconsulting/licenses/pages --jq '{status, https_enforced}'
```

An HTML content type means the request reached the apex site rather than Pages. If `curl` exits 6,
check a public resolver with `dig @1.1.1.1 +short licenses.mbseconsulting.com`; it should name
`mbseconsulting.github.io`, so a failure there is a stale local DNS cache, not an outage.
