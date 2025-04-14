* **Date:** 2025-04-13
* **Environment:** Visual Studio Code (Test explorer), GitHub Actions
* **Frameworks:** .Net6.0, xUnit, Moq

## Objective:

For Business and Data layers total 51 automated unit tests were written and performed. GitHub action workflow was added to perform these tests when changes are pushed to repository. Tests code can be found via accesing src/test directory in this repository.

---

## CI with GitHub Actions:
Git workflow was set in dotnet.yml file in .github/workflows directory.
When push is done, it runs job with tests: 

![image](https://github.com/user-attachments/assets/ba9ed275-f7bf-426d-b5f4-52764f4926f7)

Here are some logs with tests results:
![image](https://github.com/user-attachments/assets/ffdd5e1e-ef13-4727-b6be-eda1f8079d22)


---

## Results in VS Code:
![image](https://github.com/user-attachments/assets/854ec5b3-69b8-4469-a250-309c694bd258)
![image](https://github.com/user-attachments/assets/1824189d-7340-4e8e-a6c3-4727c0d059c2)
![image](https://github.com/user-attachments/assets/2b61dec5-afe0-45d9-89a6-9917359f4724)
![image](https://github.com/user-attachments/assets/ec49758b-6413-481b-9ad5-575a12f747f5)
![image](https://github.com/user-attachments/assets/f950ab05-9c2e-4c15-9c3e-b3681825bf89)
![image](https://github.com/user-attachments/assets/0e1f517e-c604-402d-9acf-600df8f85a69)


