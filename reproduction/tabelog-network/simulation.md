# 第0〜2編 共通の再現コード

Python（numpy、pandas、scipy、matplotlib）で均衡値と記事の図表を再現します。下記コードを `reproduction/simulation.py` として保存し、シリーズのルートで実行してください。

```bash
pip install numpy pandas scipy matplotlib
python reproduction/simulation.py
```

第0編のIR数値は前回原案から引き継いでいます。第1・2編は架空の商圏です。均衡の探索は接点の重根を見落とす可能性があります。

```python
"""第0〜2編の図表と第1・2編の共通均衡モデルを再現する。
実行: python reproduction/simulation.py （numpy, scipy, pandas, matplotlib が必要）
"""
from pathlib import Path
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib import font_manager
from scipy.optimize import brentq

J = 1000         # 潜在参加店舗数
M = 100000       # 月間潜在予約需要
GAMMA = 8        # 追加的ネットワーク効果
v = -3 - np.log(J)
mu = 1000        # 予約客1人当たり限界利益（円）
F_min = 4000     # 参加固定費合計の下限（円）
F_max = 110000   # 参加固定費合計の上限（円）


def demand(x, gamma=GAMMA):
    """店舗当たりの潜在予約需要。x=0では微小参入者の極限値。"""
    e = np.exp(v + gamma * x)
    return M * e / (1 + J * x * e)


def realized_demand(x, K=np.inf, gamma=GAMMA):
    """容量を超える需要は成立しない（再選択なし）。"""
    return np.minimum(demand(x, gamma), K)


def best_response(x, K=np.inf, gamma=GAMMA):
    """参加するメリットを持つ店舗の割合。"""
    q = realized_demand(x, K, gamma)
    return np.clip((mu * q - F_min) / (F_max - F_min), 0, 1)


def find_equilibria(K=np.inf, gamma=GAMMA):
    """最適反応と45度線の交点。接点（重根）は見逃す場合がある。"""
    def equation(x):
        return best_response(x, K, gamma) - x
    grid = np.linspace(0, 1, 10001)
    vals = best_response(grid, K, gamma) - grid
    roots = []
    for a, b, fa, fb in zip(grid[:-1], grid[1:], vals[:-1], vals[1:]):
        if abs(fa) < 1e-10:
            roots.append(a)
        elif fa * fb < 0:
            roots.append(brentq(equation, a, b))
    if abs(vals[-1]) < 1e-10:
        roots.append(1.0)
    return np.unique(np.round(roots, 10))


def simulate(initial_x, K=np.inf, periods=100, gamma=GAMMA):
    """最適反応の仮想的な反復。実際の月数ではない。"""
    trajectory = [initial_x]
    x = initial_x
    for _ in range(periods):
        x = best_response(x, K, gamma)
        trajectory.append(x)
    return J * np.array(trajectory)


def results_table():
    results = []
    for K in [np.inf, 100, 85, 50, 30, 25]:
        for x in find_equilibria(K):
            q = realized_demand(x, K)
            slope = (best_response(x + 1e-6, K) - best_response(x - 1e-6, K)) / 2e-6
            results.append({
                'capacity': K, 'restaurants': J*x, 'participation_rate': x,
                'demand_per_restaurant': demand(x), 'bookings_per_restaurant': q,
                'total_bookings': J*x*q, 'slope': slope,
            })
    return pd.DataFrame(results)


def create_figures(out):
    out.mkdir(parents=True, exist_ok=True)
    fonts = {f.name for f in font_manager.fontManager.ttflist}
    for font in ['Noto Sans CJK JP', 'Hiragino Sans', 'Yu Gothic', 'IPAexGothic', 'Noto Serif CJK JP']:
        if font in fonts:
            plt.rcParams['font.family'] = font
            break
    plt.rcParams.update({'font.size': 12, 'axes.spines.top': False, 'axes.spines.right': False, 'axes.unicode_minus': False, 'figure.dpi': 150})
    green, blue, gray, amber, red = '#0d9488', '#547da9', '#94a3b8', '#d97706', '#c45b53'
    def save(fig, name):
        fig.tight_layout()
        fig.savefig(out / name, dpi=180, bbox_inches='tight', facecolor='white')
        plt.close(fig)
    def axes(xlabel, ylabel):
        fig, ax = plt.subplots(figsize=(8, 4.7))
        ax.set(xlabel=xlabel, ylabel=ylabel)
        ax.grid(axis='y', alpha=.18)
        ax.set_axisbelow(True)
        return fig, ax
    # 第0編：前回原案に掲載したIR数値を使用（単位：億円）
    fig, ax = axes('決算期', '売上収益（億円）')
    idx = np.arange(3)
    for offset, vals, color, label in [(-.19, [128.84,145.01,166.23],blue,'飲食店広告'),(.19,[116.33,154.50,200.63],green,'飲食店予約')]:
        bars = ax.bar(idx+offset, vals, .36, color=color, label=label)
        ax.bar_label(bars, fmt='%.1f', padding=3, fontsize=10)
    ax.set_xticks(idx, ['2024年3月期','2025年3月期','2026年3月期'])
    ax.set_ylim(0,235); ax.legend(frameon=False, loc='upper left')
    save(fig,'00_revenue.png')
    fig, ax = axes('増収額（億円）','収益区分')
    bars=ax.barh(['飲食店予約','飲食店広告','その他純額'],[46.13,21.22,.31],color=[green,blue,gray]); ax.invert_yaxis()
    ax.bar_label(bars,labels=['+46.13（68.2%）','+21.22（31.4%）','+0.31（0.5%）'],padding=4,fontsize=11); ax.set_xlim(0,64)
    save(fig,'00_contribution.png')
    # 第1編
    x = np.linspace(0,1,1001)
    fig, ax = axes('参加店舗数（店）','店舗当たり潜在予約需要（人/月）')
    ax.plot(J*x,demand(x),color=green,lw=2.6,label='追加的ネットワーク効果あり（γ=8）')
    ax.plot(J*x,demand(x,0),color=gray,lw=2.2,ls='--',label='標準Logitのみ（γ=0）')
    ax.legend(frameon=False); ax.set_ylim(bottom=0); save(fig,'01_demand.png')
    fig, ax = axes('現在の参加店舗数（店）','参加誘因を持つ店舗数（店）')
    ax.plot(J*x,J*x,color=gray,ls='--',label='45度線'); ax.plot(J*x,J*best_response(x),color=green,lw=2.5,label='集計最適反応関数')
    for i,r in enumerate(find_equilibria()):
        n=J*r; ax.scatter(n,n,color=red if i==1 else green,zorder=5,edgecolor='white',s=65)
        ax.annotate(f'{n:.0f}店', (n,n), xytext=(9,-16 if i==2 else 9),textcoords='offset points')
    ax.set(xlim=(0,1000),ylim=(0,1050)); ax.legend(frameon=False,loc='upper left');save(fig,'01_equilibria.png')
    fig, ax = axes('最適反応の反復回数','参加店舗数（店）')
    for init,c in [(.20,amber),(.23,green)]:
        ax.plot(simulate(init),color=c,lw=2,label=f'初期 {J*init:.0f}店舗')
    ax.legend(frameon=False);ax.set_ylim(bottom=0);save(fig,'01_tipping.png')
    # 第2編
    fig, ax = axes('参加店舗数（店）','店舗当たり予約人数（人/月）')
    ax.plot(J*x,demand(x),color=gray,ls='--',lw=2,label='潜在予約需要')
    ax.plot(J*x,realized_demand(x,85),color=green,lw=2.5,label='成立予約人数')
    ax.axhline(85,color=amber,ls=':',label='容量上限：85人/月');ax.legend(frameon=False);ax.set_ylim(bottom=0);save(fig,'02_capacity_demand.png')
    fig, ax = axes('現在の参加店舗数（店）','参加誘因を持つ店舗数（店）')
    ax.plot(J*x,J*x,color=gray,ls='--',label='45度線')
    for K,c in [(np.inf,blue),(85,green),(50,amber),(25,red)]:
        label='容量制約なし' if np.isinf(K) else f'容量 {K}人/月'
        ax.plot(J*x,J*best_response(x,K),color=c,lw=2.1,label=label)
        for r in find_equilibria(K): ax.scatter(J*r,J*r,color=c,s=34,edgecolor='white',zorder=5)
    ax.set(xlim=(0,1000),ylim=(0,1050));ax.legend(frameon=False,loc='upper left');save(fig,'02_capacity_equilibria.png')
    fig, ax = axes('月間成立予約人数（人）','店舗当たり容量')
    capacities=[np.inf,100,85,50,30]
    totals=[J*find_equilibria(K)[-1]*realized_demand(find_equilibria(K)[-1],K) for K in capacities]
    bars=ax.barh(['制約なし','100人/月','85人/月','50人/月','30人/月'],totals,color=green);ax.invert_yaxis();ax.bar_label(bars,labels=[f'{q:,.0f}' for q in totals],padding=4);ax.set_xlim(0,117000);save(fig,'02_total_bookings.png')
    fig, ax=plt.subplots(figsize=(8,4.7)); idx=np.arange(8); vals=np.array([10,20,50,30,20,30,30,30]); actual=np.minimum(vals,30)
    ax.bar(idx,actual,color=green,label='成立予約');ax.bar(idx,vals-actual,bottom=actual,color=red,label='未成立需要');ax.axhline(30,color=amber,ls='--',label='予約容量'); ax.set_xticks(idx,['17時','18時','19時','20時']*2);ax.axvline(3.5,color=gray,lw=1);ax.text(1.5,54,'施策前：90人',ha='center');ax.text(5.5,54,'需要分散後：110人',ha='center');ax.set(ylim=(0,60),ylabel='予約人数（人）');ax.legend(frameon=False,loc='upper center',bbox_to_anchor=(.5,-.12),ncol=3);save(fig,'02_time_slots.png')


if __name__ == '__main__':
    root = Path(__file__).resolve().parents[1]
    print(results_table().round(4).to_string(index=False))
    print('追加的ネットワーク効果なし:', J*find_equilibria(gamma=0))
    create_figures(root / 'images' / 'tabelog-network')
```
