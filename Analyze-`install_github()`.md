- `install_github()`
  - `github_remote()`: Making `remote` object
  - `install_remote()`
    - `install()`
      - `environment:installing`
        - `packages`: 설치를 시작한 패키지의 이름을 보관
        - `remote_deps`: 설치하고자 하는 패키지의 `DESCRIPTON` 파일에 기술된 `Remotes` 항목들을 `package_deps` object 형태로 저장
      - `install_deps()`
        - `dev_package_deps()`
          - `Depth-One` package dependency만을 조회함
            - 연계된 dependency들을 다 구해 놓고 결국 버려버림
            - `deps.R` line 131
              ```
              # Only keep dependencies we actually want to use
              res[res$package %in% deps, ]
              ```
          - `package` object의 package dependency 명시 항목에 `parse_deps()`을 적용하면 `name, compare, version`을 column으로 갖는 `data.frame`이 반환됨
            - 하지만 결과적으로 `name` 컬럼만 사용하고, `compare` 항목은 버려짐
          - `Depth-One` dependency가 `package_dep` object 형태로 반환됨
        - `update.package_deps()`
          - `package_dep`의 `diff`, `installed` column의 값에 따라 `install_remote()` 호출
          - `CRAN` 패키지인 경우, 다음 케이스에 해당되면 `install_remote()` 호출
            - `diff < CURRENT`
            - `is.na(installed)`
          - `CRAN` 패키지가 아닌 경우, 다음 케이스에 해당되면 `install_remote()` 호출
            - `diff == UNAVAILABLE`
            - `diff == AHEAD`
