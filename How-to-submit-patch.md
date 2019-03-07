1. Watch libxcam project <BR>
  go to [libxcam](https://github.com/intel/libxcam), and hit 'watch'. <BR>
  Then you can receive any others commit/comments
1. Fork libxcam to your own account, hit 'fork' <BR>
1. Get libxcam code to local. <BR>
      `$ git clone git@github.com:user/libxcam.git`
1. Add 'upstream' for rebase <BR>
      `$ git remote add upstream https://github.com/intel/libxcam.git` <BR>
      `$ git fetch upstream` <BR>
1. Edit patch.
1. Format patch before commit. <BR>
      `$ ./code_style.sh` <BR>
      `$ git commit -m "xxxx"`
1. Rebase with upstream <BR>
      `$ git fetch upstream` <BR>
      `$ git rebase upstream/master` <BR>
  If failed, fix conflicts first.
1. Push commit to your account. <BR>
      `$ git push origin`
1. Go to github home, create 'pull request'
1. Wait for review, If accepted, maintainer would merge to upstream; else, continue edit patch

#### How to sync up local repo with upstream
* Every time, before edit source code, run <BR>
      `$ git fetch upstream` <BR>
      `$ git rebase upstream` <BR>
* If there's conflicts but you are sure can be fixed. try to edit conflict files, then<BR>
      `$ git add  xxxx` # xxxx means conflict files<BR>
      `$ git rebase --continue`

* If maintainer fixed your patch. Try <BR>
      `$ git fetch upstream` <BR>
      `$ git format-patch -2` #backup your local patches, 2 means there are 2 local patches to backup  <BR>
      `$ git reset --hard upstream/master` # be careful of --hard, this may reset all your local patches. that's why need to backup at first <BR>
      `$ git am 000*.patch` # to restore you local patches, if there's conflicts, try to fix.