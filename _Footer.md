\documentclass[%
% border=1pt
  border={20pt 20pt 20pt 20pt} %left right bottom top
]{standalone}
\usepackage[utf8]{inputenc}
\usepackage{pgfplots}

\begin{document}
\caption{
$$\sigma'(x) = \frac{e^{-x}}{(1+e^(-x))^2}$$
$$\sigma(x) = \frac{1}{1+e^{-x}} $$}
\begin{tikzpicture}
\begin{axis}  
   
   
\addplot[color=black]{(1)/(1+exp(-x)};
\addplot[color=red]{(exp(-x))/(1+exp(-x))^2};
\end{axis}
\end{tikzpicture}
\end{document}
