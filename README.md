def bisection(f, a, b, tol=1e-6, max_iter=100):
  
    if f(a) * f(b) >= 0:
        print("شرط تغییر علامت برقرار نیست!")
        return None

    for i in range(max_iter):
        c = (a + b) / 2 
        fc = f(c)

        print(f"Iteration {i+1}: a={a}, b={b}, c={c}, f(c)={fc}")

      
        if abs(fc) < tol or (b - a) / 2 < tol:
            return c

   
        if f(a) * fc < 0:
            b = c
        else:
            a = c

    print("به حداکثر تکرار رسیدیم.")
    return (a + b) / 2
