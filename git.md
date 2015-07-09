## git 도우미

 * doc을 fork합니다.

 포크한 USER를 기준으로


    ~/work$ git clone git@github.com:USER/doc.git
    ~/work$ cd doc
    ~/work/doc master$

 * .git/config 에 upstream 추가


    [branch "upstream"]
    url = git@github.com:juliakorea/doc.git
    fetch = +refs/heads/*:refs/remotes/upstream/*

## 번역 브랜치 만들기

 * getting-started 번역 예


    ~/work/doc master$ git checkout -b getting-started
    Switched to a new branch 'getting-started'

    ~/work/doc master$ cp ../julia/doc/manual/getting-started.rst codex/julia/doc/manual/
    ~/work/doc master$ cp ../julia/doc/manual/getting-started.rst src/julia/doc/manual/getting-started.rst.txt

    getting-started.rst.txt 는 각 라인의 시작에 다음을 추가 ( https://github.com/juliakorea/doc/blob/master/src/julia/doc/manual/introduction.rst.txt 참고 )

    ++ 번역함
    -- 영어 원문
    == 변화없음

## 쉘에 작업 브랜치 표시하기 (.profile 등에 추가)
    # git
    c_cyan=`tput setaf 6`
    c_red=`tput setaf 3`
    c_green=`tput setaf 3`
    c_sgr0=`tput sgr0`
    parse_git_branch () {
       if git rev-parse --git-dir >/dev/null 2>&1
       then
          gitver=$(git branch 2>/dev/null| sed -n '/^\*/s/^\* //p')
       else
          return 0
       fi
       echo -e "" $gitver
    }
    branch_color () {
       if git rev-parse --git-dir >/dev/null 2>&1
       then
          color=""
          if git diff --quiet 2>/dev/null >&2
          then
             color="${c_green}"
          else
             color=${c_red}
          fi
       else
          return 0
       fi
       echo -ne $color
    }