### push 오류 상황

원격저장소와 cmd환경, PC환경내 동일한 위치에서 파일을 생성한뒤 push는 정상적으로 작동.

하지만 두번째에 똑같은 환경에서 똑같은 파일안에 변경점을 넣은후 add, commit까지는 정상적으로 작동되었지만 push 오류.

"""

     ! [rejected]        master -> master (fetch first)
    error: failed to push some refs to 'https://github.com/ourinon/Git-Tutorial.git'
    hint: Updates were rejected because the remote contains work that you do
    hint: not have locally. This is usually caused by another repository pushing
    hint: to the same ref. You may want to first integrate the remote changes
    hint: (e.g., 'git pull ...') before pushing again.
    hint: See the 'Note about fast-forwards' in 'git push --help' for details.

"""

이는 원격저장소에 있는 파일의 형태와 내가 가지고있는 로컬 저장소의 형태가 달라서 생긴 문제였다. 

즉, 내가 만든 변경사항의 commit까지는 올바른것이었지만 push를 하기엔 서로의 파일 상태가 달라서 충돌이 생긴것이었다.

"""

    git pull


"""
명령어를 통해  fetch, merge를 한꺼번에 시켜 원격저장소의 파일 상태를 내 로컬저장소에 적용시킨후 push한다.

"""

    >git pull
    remote: Enumerating objects: 4, done.
    remote: Counting objects: 100% (4/4), done.
    remote: Compressing objects: 100% (3/3), done.
    remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
    Unpacking objects: 100% (3/3), done.
    From https://github.com/ourinon/Git-Tutorial
       a5ecff2..05164fb  master     -> origin/master
    Merge made by the 'recursive' strategy.
     README.md | 21 +++++++++++++++++++++
     1 file changed, 21 insertions(+)
     create mode 100644 README.md

    \Git-Tutorial>git push
    Enumerating objects: 9, done.
    Counting objects: 100% (8/8), done.
    Delta compression using up to 6 threads
    Compressing objects: 100% (3/3), done.
    Writing objects: 100% (5/5), 609 bytes | 609.00 KiB/s, done.
    Total 5 (delta 0), reused 0 (delta 0)
    To https://github.com/ourinon/Git-Tutorial.git
       05164fb..e629a28  master -> master

"""


