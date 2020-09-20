```
Monad는 박스다.
List 라는 박스 에는 숫자 배열이 있다.
fmap 이란 함수는 박스 마다 계산방식이 다르다.
do 박스 안에는 같은 종류의 박스만 들어올수 있다.
do 박스 안에 박스는 박스마다 행동이 다르다.


```

```
module Main where

import Lib ()
import Control.Monad.State ( get, put, State, runState, execState, evalState)
import Debug.Trace

f1 :: [Integer] -> [Integer]
f1 = fmap (+2)


f2 :: [Integer]
f2 = do
    x <- [1,2,3]
    y <- [4,5,6]
    () <- trace ("(x,y: " ++ show x ++ "," ++ show y ++ ")") (return ())
    return (x + y)  -- [5,6,7,6,7,8,7,8,9]

f3 :: Maybe Integer
f3 = do
    x  <- Just 3
    y  <- Just 8
    () <- trace ("(x,y: " ++ show x ++ "," ++ show y ++ ")") (return ())
    return (x + y)  -- Just 11


f4 :: Integer
f4 = 
    let x    = 5
        fun1 = (+2)
        fun2 = (*2)
    in fun1 . fun2 $ x  -- 12


f5 :: Integer
f5 = fun1 . fun2 $ x  -- 12
    where x    = 5
          fun1 = (+2)
          fun2 = (*2)


f6 :: State Integer Integer
f6 = do
    n <- get
    -- () <- trace ("n: " ++ show n) (return ())
    put (n+1)
    return $ n * 2

f7 :: State Integer [Integer]
f7 = do
    n <- get
    -- () <- trace ("n: " ++ show n) (return ())
    put (n+1)
    return $ [n * 2]
    
-- flip



main :: IO ()
main = do
    putStrLn $ show $ f1 [1,2,3]
    putStrLn $ show $ f2
    putStrLn $ show $ f3
    putStrLn $ show $ f4
    putStrLn $ show $ f5
    putStrLn $ show $ runState f6 3  -- (6,4)
    putStrLn $ show $ execState f6 3  -- 4
    putStrLn $ show $ evalState f6 3  -- 6

-- main = someFunc

```