# Domaći zadatak iz Tehničke dokumentacije

## Zadatak

Napiši program koji na osnovu uneta dva realna broja – dužine kateta pravouglog trougla a i b – izračunava i ispisuje njegovu površinu P.

$$
P = \frac{a \cdot b}{2}
$$


### Algoritamska šema

![MojAlgoritan](https://github.com/user-attachments/assets/31dd529e-39c2-444e-a841-73f55a8fdf97)


## Rešenje

``` cs

using System;

namespace ConsoleApp1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Unesi dužinu katete a:");
            double.TryParse(Console.ReadLine(), out double a);

            Console.WriteLine("Unesi dužinu katete b:");
            double.TryParse(Console.ReadLine(), out double b);

            double P = (a * b) / 2;

            Console.WriteLine("Površina pravouglog trougla je " + P);
        }
    }
}
``` 


### Test primeri

Test primer 1:

``` text
Unesi duzinu katete a:
13
Unesi duzinu katete b:
23
Povrsina pravouglog trougla je 149.5

C:\Users\lazar\source\repos\ConsoleApp1\ConsoleApp1\bin\Debug\ConsoleApp1.exe (process 7068) exited with code 0 (0x0).
Press any key to close this window . . .
```

Test primer 2:

``` text
Unesi duzinu katete a:
10
Unesi duzinu katete b:
15
Povrsina pravouglog trougla je 75

C:\Users\lazar\source\repos\ConsoleApp1\ConsoleApp1\bin\Debug\ConsoleApp1.exe (process 16644) exited with code 0 (0x0).
Press any key to close this window . . .
```

### Objekti

| Redni broj | Promenljiva | Tip promenljive |
|-----------|------------|----------------|
| 1.        | `a`        | `double`       |
| 2.        | `b`        | `double`       |
| 3.        | `P`        | `double`       |
