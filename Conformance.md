# Conformance Scripts

## Cppcheck
First ensure that cppcheck is installed on your system -- to install cppcheck on
ubuntu `sudo apt install cppcheck`

To run: `cppcheck -i <directory or filename>`

For more information view the cppcheck [man
page](http://manpages.ubuntu.com/manpages/xenial/man1/cppcheck.1.html)


## clang-format
Ensure that your change conforms with the Google C++ style guide.

Running the following command before commit will show you if any changes are needed:

```bash
git diff | clang-format-diff-3.9 -p 1 -style=file
```

If you are happy with the changes, running the following command will apply them:

```bash
git diff | clang-format-diff-3.9 -p 1 -style=file -i
```

**If you have already commited the code, you can run:**
```bash
git show HEAD | clang-format-diff-3.9 -p 1 -style=file -i
```
This will change the coding style of the top commit.


## Commit messages

Commit messages should follow the format guidelines outlined below.

#### commit message expected format:
```bash
Subject -- a title for the patch (<50 characters)

Detailed description

Jira: (link to JIRA issue) and or Github: (#)
Test: (what tests are expected to pass)
Signed-off-by: (Author name & author email address)
```

#### commit message sample:
```bash
Fix main transporters

Realignment of the pattern buffers, ensuring that transported
biological matter materializes in the correct sequence.

Jira: [NCC-1701](direct link to Jira issue) & Github: #1701
Tests: Successful transport of tribbles
Signed-off-by: Montgomery Scott <scotty@federation.com>
```

**In addition, in the case that the commit is a work around for a known
issue which needs more time to be properly fixed, the commit should
have the following title:** `REVERTME: Summary of the workaround`
