# 학습 목표
* 자연수, 솟수, 합성수의 정의를 이해하고 숙지
* Python의 몇몇 statement를 활용해서 코드를 작성하고 실행해 보기를 체험
* pytest를 활용하여 코딩을 쉽게 하기 체험

# 사용한 수학 정의
## 1. 자연수(Natural numbers)
사물을 셀 때 사용하는 수. 1, 2, 3, ...

양의 정수

## 2. 솟수(Prime numbers)
1과 자기 자신으로만 나눌 수 있고, 그 이외의 다른 자연수로는 나눌 수 없는 자연수(2, 3, 5, 7, 11, 13, 17, ...)

## 3. 합성수(Composite numbers)
솟수의 곱으로 나타낼 수 있는 자연수(4 = 2 X 2, 6 = 2 X 3)

# 사용한 Python 개념과 statements, functions
## 0. True, False
## 1. variable
## 2. def(function)
## 3. type
## 4. print
## 5. if else
## 6. return
## 7. assert
## 8. range
## 9. for
## 10. list
## 11. set

# 에스테라토스테네스의 체를 함수로 구현한 예입니다.

`def sieve(n):
    """
    A prime number is a natural number that has
    exactly two distinct natural number divisors: 1 and itself.
    To find all the prime numbers less than or equal to a given integer n
    by Eratosthenes' method:
        1. Create a list of consecutive integers
            from 2 through n: (2, 3, 4, ..., n).
        2. Initially, let p equal 2, the smallest prime number.
        3. Enumerate the multiples of p by counting to n from 2p
            in increments of p, and mark them in the list
            (these will be 2p, 3p, 4p, ...; the p itself should not be marked).
        4, Find the first number greater than p in the list that is not marked.
            If there was no such number, stop. Otherwise,
            let p now equal this new number (which is the next prime),
            and repeat from step 3.
        5. When the algorithm terminates,
            the numbers remaining not marked in the list are
            all the primes below n.
    """
`
`def seive():
    numbers = range(2, 100)  # numbers = [2, 3, 4, ..., 99]
    marked = []
    composites = []

    for p in numbers:
        if p not in marked:
            for i in numbers:
                if p * i not in marked and p * i in numbers:
                    marked.append(p * i)
                    composites.append(p * i)

    primes = set(numbers) - set(composites)
    if n in primes:
        print "\n %d is a prime number" % (n)
        return True
    else:
        print "\n %d is not a prime number" % (n)
        return False
`
