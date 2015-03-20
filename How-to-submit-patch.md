
1. Watch libxcam project <BR>
  go to <https://github.com/01org/libxcam>, and hit 'watch'. <BR>
  Then you can receive any others commit/comments
1. Fork libxcam to your own account, hit 'fork' <BR>
1. Get libxcam code to local. <BR>
      `git clone git@github.com:user/libxcam.git`
1. Add 'upstream' for rebase <BR>
      `git remote add upstream https://github.com/01org/libxcam.git` <BR>
      `git fetch upstream` <BR>
1. Edit patch.
1. Format patch before commit. <BR>
      `./code_style.sh` <BR>
      `git commit -m "xxxx"`
1. Rebase with upstream <BR>
      `git fetch upstream` <BR>
      `git rebase upstream/master` <BR>
  If failed, fix conflicts first.
1. Push commit to your account. <BR>
      `git push origin`
1. Go to github home, create 'pull request'
1. Wait for review, If accepted, maintainer would merge to upstream; else, continue edit patch

* Every time, before edit source code, run <BR>
      `git fetch upstream` <BR>
      `git rebase upstream` <BR>
