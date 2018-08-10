

Create issue here https://01.org/jira/projects/IAHWC/issues/IAHWC-20?filter=allopenissues.

Send in a pull request and assign a reviewer (kalyankondapally).

Feel free to ping/discuss in IRC #projectceladon

##Commit Template:

Summary of the patch.

Description of the fix.

Jira: (Link to Jira)

Test: (What tests are expected to pass).

Signed-off-by: <Author/Contributor>
Tracking temporary patches

In case the commit is a work around for a known issue which needs more time to be properly fixed, the commit should have a tag -

REVERTME: Summary of the workaround

## Coding style
Ensure that your change conforms with the Google C++ style guide. Running the following command before commit will show you if any changes are needed: 

git diff | clang-format-diff-3.9 -p 1 -style=file

If you are happy with the changes, running following command will apply the changes:

git diff | clang-format-diff-3.9 -p 1 -style=file -i

If you have committed the code, you can run
git show HEAD | clang-format-diff-3.9 -p 1 -style=file -i
it will change the coding style for top commit
