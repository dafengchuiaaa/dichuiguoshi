# Rose 公式的五点反框架

对一个有限直觉主义 Kripke 框架，下面的定理给出一条与赋值无关的判据，决定 Rose 公式是否有效。它同时确定了唯一的最小反框架。

设

$$
D=\neg p\vee\neg q,\qquad B=\neg D\vee\neg\neg D,\qquad
H=(\neg\neg D\to D),\qquad \rho=((H\to B)\to B).
$$

令 $T$ 为下图的五点偏序，图中较高的点是后继，线段表示覆盖关系。

```text
a   b
 \ /
  u   c
   \ /
    r
```

**定理。** 对每个有限偏序 $F$，以下两条等价。

1. $F\not\models\rho$，即存在一个上闭赋值和一个不强迫 $\rho$ 的点。
2. 存在 $x\in F$，使整个生成锥 $\uparrow x=\{s\in F:x\le s\}$ 有到 $T$ 的满 p-morphism。

这里 p-morphism 指保序映射 $f$，并且对每个 $s$ 及每个 $v\ge f(s)$，都存在 $t\ge s$ 使 $f(t)=v$。换言之，$f(\uparrow s)=\uparrow f(s)$ 对定义域中的每一点都成立。

## 从满射得到反例赋值

在 $T$ 上取 $V(p)=\{a,c\}$、$V(q)=\{b,c\}$。终点 $a,b$ 强迫 $D$，终点 $c$ 强迫 $\neg D$，故 $r\nVdash B$。在 $u$ 及三个终点上，$B$ 都成立。又因 $u$ 看得到强迫 $p$ 的 $a$ 和强迫 $q$ 的 $b$，而其上方的两个终点都强迫 $D$，有 $u\Vdash\neg\neg D$ 且 $u\nVdash D$。这给出 $r\nVdash H$。于是 $r$ 的每个强迫 $H$ 的后继都强迫 $B$，故 $r\Vdash H\to B$，从而 $r\nVdash\rho$。

沿满 p-morphism 取原子赋值的逆像，公式的强迫关系逐式保持。蕴涵的归纳步正好用到保序和后继提升。生成锥内的上闭真集也是 $F$ 的上闭集，因此同一赋值给出 $F$ 上的反例。

## 从反例赋值构造整个锥上的映射

称极大点为终点。有限性保证每个点都可延伸到终点。由强迫的持久性，$s\Vdash\neg D$ 当且仅当 $s$ 上方没有终点强迫 $D$；$s\Vdash\neg\neg D$ 当且仅当 $s$ 上方每个终点都强迫 $D$。所以 $s\nVdash B$ 恰好表示它上方既有强迫 $D$ 的终点，也有不强迫 $D$ 的终点。称这样的 $s$ 为混合点。

若 $F\not\models\rho$，外层蕴涵的语义给出一点 $w$，满足 $w\Vdash H\to B$ 且 $w\nVdash B$。在 $\uparrow w$ 的混合点中取一个极大元 $x$。由持久性，$x\Vdash H\to B$，又因 $x\nVdash B$，可知 $x\nVdash H$。依 $H$ 的定义，存在 $y\ge x$ 使

$$
y\Vdash\neg\neg D,\qquad y\nVdash D.
$$

因此 $y$ 上方的终点都强迫 $D$，且 $y>x$。由 $y\nVdash\neg p\vee\neg q$，在其上方分别取强迫 $p$ 和强迫 $q$ 的点，再将它们延伸到终点 $a',b'$。强迫 $D$ 的终点不能同时强迫 $p,q$，所以 $a'\ne b'$。由 $x$ 混合，还可取 $c'\ge x$ 为不强迫 $D$ 的终点。它不在 $y$ 上方。

给 $\uparrow x$ 的每个终点着色。将 $a'$ 着为 $a$ 色，将其余强迫 $D$ 的终点全着为 $b$ 色，将不强迫 $D$ 的终点全着为 $c$ 色。对每个 $s\ge x$，令 $C(s)$ 为 $s$ 上方出现的终点颜色集合。由于 $x$ 是极大的混合点，每个 $s>x$ 或只见 $c$ 色，或只见 $a,b$ 两色中的一种或两种。故下表定义了整个锥上的映射。

| $C(s)$ | $f(s)$ |
|---|---|
| $\{a,b,c\}$（仅 $s=x$） | $r$ |
| $\{a,b\}$ | $u$ |
| $\{a\}$ | $a$ |
| $\{b\}$ | $b$ |
| $\{c\}$ | $c$ |

**保序。** 若 $s\le t$，则 $C(t)\subseteq C(s)$。表中五个颜色集合按反包含排序，正好给出 $T$ 的偏序，故 $f(s)\le f(t)$。

**后继提升。** 给定 $v\ge f(s)$。等号情形取 $t=s$。若 $v$ 是严格在 $f(s)$ 上方的终点，其颜色属于 $C(s)$，取 $s$ 上方任一该色终点即可。余下唯一的情形是 $f(s)=r$、$v=u$。此时 $s=x$，取前面由 $x\nVdash H$ 得到的 $y$。它看得到 $a',b'$，且其上方没有 $c$ 色终点，故 $C(y)=\{a,b\}$，即 $f(y)=u$。

因为 $f(x)=r$，后继提升同时给出满射性。定理得证。

## 最小性与特征公式

任何有限反框架都含有满射到 $T$ 的锥，因此至少有五点。若恰有五点，该锥就是整个框架，映射是双射；后继提升使逆映射也保序。因此 $T$ 在同构意义下是唯一的五点反框架。

按有限有根框架的 Jankov 特征公式定理，$T$ 的特征公式 $\chi_T$ 恰在某个生成锥满 p-morphic 映到 $T$ 的框架上失效。因此，对每个有限框架 $F$，有 $F\models\rho$ 当且仅当 $F\models\chi_T$。这里比较的是框架有效性，即对所有赋值量化后的性质。

## 文献与对象对应

- G. F. Rose，*Propositional Calculus and Realizability*，Transactions of the American Mathematical Society **75** (1953), 1–19。定理 6.1 的证明在第 11 页写出本式，原文的两个变量对应 $p,q$，析取项次序对调。第 12 页用矩阵 $J_3$ 证明不可证。[原文](https://doi.org/10.1090/S0002-9947-1953-0055952-4)
- *Logics of Proof-Theoretic Validity* 并列写出 Scott 公理及其 Rose 代换。将 Scott 公理中的 $A$ 取为 $D$ 即得到相应的 Rose 写法。在假设 $\neg\neg D\to D$ 下，$D$ 与 $\neg\neg D$ 等价，因此内层蕴涵的后件取 $\neg D\vee D$ 或 $\neg D\vee\neg\neg D$ 给出 IPC 等价的公式。[论文](https://doi.org/10.1007/s11245-025-10248-7)

上述文献确认了公式来源及代换关系。本次查阅未定位到直接陈述上述五点满射刻画的文献；这里给出完整证明，发表优先权仍待查证。
