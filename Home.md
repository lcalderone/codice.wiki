def FIT(data_x, data_y):
  y = copy.deepcopy(data_y)
  x = copy.deepcopy(data_x)
  
  # andamento lineare
  m1, q1 = np.polyfit(x ,y, 1)
  y_pred = m1*x+q1
  chi_lineare = scipy.stats.chisquare(f_obs=np.array(y, dtype=np.float64), f_exp=np.array(y_pred, dtype=np.float64))

  # andamento polinomiale di secondo grado
  m2, q2, r2 = np.polyfit(x ,y, 2)
  y_pred = m2*x**2+q2*x+r2
  chi_2grado = scipy.stats.chisquare(y, y_pred)

  # andamento polinomiale di terzo grado
  m3, q3, r3, l3 = np.polyfit(x ,y, 3)
  y_pred = m3*x**3+q3*x**2+r3*x+l3
  chi_3grado = scipy.stats.chisquare(f_obs=np.array(y, dtype=np.float64), f_exp=np.array(y_pred, dtype=np.float64))

  # andamento polinomiale di quarto grado
  m4, q4, r4, l4, n4 = np.polyfit(x ,y, 4)
  y_pred = m4*x**4+q4*x**3+r4*x**2+l4*x+n4
  chi_4grado = scipy.stats.chisquare(y, y_pred)

  # andamento polinomiale di quarto grado
  m5, q5, r5, l5, n5, b5 = np.polyfit(x ,y, 5)
  y_pred = m5*x**5+q5*x**4+r5*x**3+l5*x**2+n5*x+b5
  chi_5grado = scipy.stats.chisquare(f_obs=np.array(y, dtype=np.float64), f_exp=np.array(y_pred, dtype=np.float64))

  # andamento polinomiale di quarto grado
  m6, q6, r6, l6, n6, b6, f6 = np.polyfit(x ,y, 6)
  y_pred = m6*x**6+q6*x**5+r6*x**4+l6*x**3+n6*x**2+b6*x+f6
  chi_6grado = scipy.stats.chisquare(f_obs=np.array(y, dtype=np.float64), f_exp=np.array(y_pred, dtype=np.float64))

  # andamento esponenziale
  def function(x, a, b):
    return a*np.exp(b*x)

  p0 =(15 , 0.1)
  popt,cov = scipy.optimize.curve_fit(function, x, y, p0)
  a,b = popt
  y_pred = function(x, a, b)
  chi_espon = scipy.stats.chisquare(y, y_pred)


  return(chi_lineare[0], chi_espon[0], chi_2grado[0], chi_3grado[0], chi_4grado[0], chi_5grado[0], chi_6grado[0])