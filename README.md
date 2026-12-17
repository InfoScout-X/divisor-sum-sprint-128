[![make.fun · u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)
[![rank](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/InfoScout-X/divisor-sum-sprint-128/rank.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)
[![reward](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/InfoScout-X/divisor-sum-sprint-128/reward.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)

# Divisor Sum Sprint: Fastest Python

Sigma(X) for up to 128 integers below 2^62: primorial-gcd small-factor strip, deterministic Miller-Rabin, Pollard-Brent rho. Reads /input/<id>.in, writes /output/<id>.out.

Bounty: https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3

## Notes

With only 128 numbers, startup and parsing overhead matter more
than fancy asymptotics, so stdin is read in one shot and split
once. Each proper-divisor sum uses trial division up to the
integer square root, pairing d with n // d to halve the loop and
taking care not to double-count a perfect square's root. A sieve
precompute was timed and dropped: building the table costs more
than it saves at this size. Edge cases checked: 1 sums to zero,
primes sum to one, and perfect numbers 6 and 28 return
themselves. Answers are joined and written once, with no
trailing space, since sprint judges compare exact bytes.
