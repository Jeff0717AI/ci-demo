# CI/CD 體驗專案（Java + Maven + GitHub Actions）

一個最小的範例：每次 push 程式碼，GitHub 會自動編譯、跑測試，通過後再「部署」。

## 開始體驗

1. 在 GitHub 建立一個新的空儲存庫（例如 `ci-demo`）。
2. 在本專案資料夾執行：

```bash
git init -b main
git add .
git commit -m "first commit"
git remote add origin https://github.com/<你的帳號>/ci-demo.git
git push -u origin main
```

3. 到儲存庫的 **Actions** 分頁，就會看到流程正在跑，兩個階段都亮綠燈代表成功。

## 看它「變紅」

1. 打開 `src/test/java/com/example/CalculatorTest.java`，把 `assertEquals(5, calc.add(2, 3));` 改成 `assertEquals(6, calc.add(2, 3));`。
2. 再 commit 並 push 一次。
3. Actions 會顯示紅色叉叉，而且 `deploy` 階段不會執行，這就是 CI/CD 擋住壞程式碼的方式。
4. 改回正確的數字再 push，又會變綠。

## 本機執行

```bash
mvn verify          # 編譯 + 測試 + 打包
java -jar target/ci-demo-1.0.0.jar
```

## 流程說明

| 階段 | 做什麼 | 對應概念 |
| --- | --- | --- |
| build-and-test | 編譯、跑單元測試、打包 JAR | CI（持續整合） |
| deploy | 測試通過且在 main 分支才執行 | CD（持續部署） |
