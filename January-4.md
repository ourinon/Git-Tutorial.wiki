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

