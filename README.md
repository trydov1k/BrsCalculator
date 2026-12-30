# BRS Calculator

**English** · [Русский](README.ru.md)

BRS Calculator helps students track coursework in a weighted, points-based grading system (БРС). Enter your scores and choose a target grade to see how many more points you need.

**University support.** Only Ural Federal University (UrFU) grading rules are currently available. Support for other universities is planned.

## From coursework to a target grade

1. **Set up a course.** Group courses by semester and set the weights for lectures, practical classes and labs.
2. **Track your scores.** Enter results for individual assignments to see how they contribute to the course total.
3. **Choose a goal.** Select a grade or a pass for a pass/fail course. The calculator shows your current score, target, remaining gap and projected result.

## Example · Can I reach 80 points?

Suppose labs account for 40% of your course score. The rest of your coursework already contributes 48 points.

| Component | Current score | With a higher lab score |
| --- | ---: | ---: |
| Labs out of 100 | 70 | 80 |
| Weighted lab contribution | 28 | 32 |
| Other coursework | 48 | 48 |
| **Course total** | **76** | **80** |

You need **4 more course points**. Raising your lab score by 10 points would close the gap if everything else stayed the same.

## Technology

The application uses C# and .NET 10, Blazor WebAssembly with MudBlazor, ASP.NET Core Web API, EF Core and PostgreSQL.

## About this project

BRS Calculator is an independent project. This repository describes the product. The source code is private.
