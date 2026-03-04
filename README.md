# WHY-NOTHING-CAN-TRAVEL-FASTER-THAN-LIGHT
# speed_of_light_phase.py
# WHY NOTHING CAN TRAVEL FASTER THAN LIGHT
# TOROIDAL PHASE MATHEMATICS -- Matematica-tor
#
# ============================================================
# GOOGLE COLAB:
#   1. colab.research.google.com -> New notebook
#   2. Paste this entire file into one cell
#   3. Shift+Enter to run
#   4. Files panel (left) -> download PNG and GIF
# ============================================================
#
# PRIMARY:   theta in [0,1),  omega,  K
# SECONDARY: distance, velocity, c -- ALL derived
#
# CORE ARGUMENT:
#   D_ij = 1 - cos(2*pi*Delta_theta)   phase distance
#   D_ij in [0, 2]  ALWAYS  (cos >= -1 is a trig identity)
#   D=2 requires Delta=0.5 (half cycle = antipodal on torus)
#   Torus wraps: Delta=0.5+e = Delta=0.5-e from other side
#   => D=2 is unreachable from either direction
#   => This IS the c barrier. NOT a postulate. Topology.
#
#   Speed of light = max rate of phase correlation propagation:
#   v = |dC/d(Delta)| = 2*pi*|sin(2*pi*Delta)|
#   v -> 0 as Delta -> 0.5 (speed vanishes at the barrier)
#
# BONUS -- QUANTUM NONLOCALITY:
#   Entangled: theta_1=theta_2 => C=1, D=0
#   "Adjacent" in phase space regardless of 3D distance
#   Correlation transmits WITHOUT crossing D=2
#   => Does not violate c. Different space.

try:
    import google.colab
    IN_COLAB = True
    SAVE_PATH = '/content/'
    print("Google Colab detected")
except ImportError:
    IN_COLAB = False
    SAVE_PATH = ''
    print("Local Python")

import numpy as np
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import matplotlib.animation as animation

phi   = (1.0 + np.sqrt(5.0)) / 2.0
alpha = 1.0 / 137.035999084

# ---------------------------------------------------------------
# CORE NUMBERS
# ---------------------------------------------------------------
Delta = np.linspace(0.0, 0.5, 1000)
D_ij  = 1.0 - np.cos(2.0*np.pi*Delta)
C_ij  = np.cos(2.0*np.pi*Delta)
v_prop = np.abs(2.0*np.pi*np.sin(2.0*np.pi*Delta))
v_max  = np.max(v_prop)
v_norm = v_prop / v_max

print("="*55)
print("D_ij = 1 - cos(2*pi*Delta_theta)")
print("="*55)
for d in [0.0, 0.1, 0.25, 0.4, 0.499, 0.5]:
    D = 1-np.cos(2*np.pi*d)
    v = abs(2*np.pi*np.sin(2*np.pi*d))/v_max
    tag = " <- MAX v=c" if d==0.0 else " <- D=2 BARRIER v=0" if d==0.5 else ""
    print(f"  Delta={d:.3f}  D={D:.4f}  v/c={v:.4f}{tag}")

print()
print("  D in [0,2] ALWAYS  (cos cannot go below -1)")
print("  D=2 is topological -- NOT Einstein's postulate")

# ---------------------------------------------------------------
# STATIC PLOT
# ---------------------------------------------------------------
fig = plt.figure(figsize=(20,13))
fig.patch.set_facecolor('#0a0a1a')
fig.suptitle(
    'Why Nothing Can Travel Faster Than Light\n'
    'D_ij = 1-cos(2*pi*Delta_theta)  in [0,2]  |  '
    'D=2 is topologically unreachable  |  Not a postulate. Geometry.',
    fontsize=11, color='white', fontweight='bold')

# 1 D_ij and C_ij
a1=fig.add_subplot(2,3,1); a1.set_facecolor('#0a0a1a')
a1.plot(Delta, D_ij, 'magenta', lw=2.5, label='D_ij = 1-cos(2*pi*Delta)')
a1.plot(Delta, C_ij, 'gold',    lw=2.5, label='C_ij = cos(2*pi*Delta)')
a1.axhline(2.0, color='red',  lw=2, ls='--', label='D=2: topological limit (c)')
a1.axhline(0.0, color='cyan', lw=1, ls='--', alpha=0.5, label='D=0: same phase')
a1.fill_between(Delta, D_ij, 2.0, alpha=0.1, color='red', label='forbidden D>2')
a1.set_xlabel('Delta_theta', color='white')
a1.set_ylabel('D_ij  /  C_ij', color='white')
a1.set_title('Phase distance D_ij in [0,2]\nD=2: cos=-1 trig identity\nCannot be exceeded', color='white', fontsize=8)
a1.legend(fontsize=7, facecolor='#0a0a1a', labelcolor='white')
a1.tick_params(colors='white')
for sp in a1.spines.values(): sp.set_edgecolor('gray')

# 2 propagation speed
a2=fig.add_subplot(2,3,2); a2.set_facecolor('#0a0a1a')
a2.plot(Delta, v_norm, 'gold', lw=2.5, label='v/c = |sin(2*pi*Delta)|')
a2.axhline(1.0, color='white', lw=1.5, ls='--', alpha=0.5, label='v=c max')
a2.axhline(0.0, color='red',   lw=1.5, ls='--', alpha=0.5, label='v=0 at barrier')
a2.axvline(0.25, color='cyan', lw=1, ls=':', alpha=0.5)
a2.axvline(0.5,  color='red',  lw=2, ls=':', alpha=0.7)
a2.fill_between(Delta, v_norm, 0, where=(Delta>0.45), alpha=0.2, color='red')
a2.set_xlabel('Delta_theta', color='white')
a2.set_ylabel('v/c', color='white')
a2.set_title('v = |dC/d(Delta)|\nv->0 as Delta->0.5\nSpeed vanishes at D=2 barrier', color='white', fontsize=8)
a2.legend(fontsize=7, facecolor='#0a0a1a', labelcolor='white')
a2.tick_params(colors='white')
for sp in a2.spines.values(): sp.set_edgecolor('gray')

# 3 torus polar
a3=fig.add_subplot(2,3,3, projection='polar')
a3.set_facecolor('#0a0a1a')
th_c=np.linspace(0,2*np.pi,500)
a3.plot(th_c, np.ones_like(th_c)*0.9, 'gray', lw=0.5, alpha=0.3)
a3.scatter([0],[0.9],c='gold',s=200,zorder=10,label='particle 1 (source)')
a3.plot([0,0],[0,0.9],'gold',lw=2)
th2=2*np.pi*0.25
a3.scatter([th2],[0.9],c='cyan',s=150,zorder=10,label='Delta=0.25 D=1.0')
a3.plot([0,th2],[0,0.9],'cyan',lw=1.5,alpha=0.7)
th3=np.pi
a3.scatter([th3],[0.9],c='red',s=200,zorder=10,label='Delta=0.5 D=2 BARRIER')
a3.plot([0,th3],[0,0.9],'red',lw=2,ls='--')
th_arc=np.linspace(0,th3,100)
a3.plot(th_arc,np.ones_like(th_arc)*0.5,'red',lw=1.5,alpha=0.5)
a3.set_title('Torus antipodal point = D=2\nTorus wraps: cannot go further\nGeometry forbids D>2', color='white', fontsize=8)
a3.set_facecolor('#0a0a1a'); a3.tick_params(colors='white')
a3.legend(fontsize=7,facecolor='#0a0a1a',labelcolor='white',loc='upper right')

# 4 3D vs phase distance
a4=fig.add_subplot(2,3,4); a4.set_facecolor('#0a0a1a')
r3d=np.linspace(0.01,10,500)
C_r=np.exp(-r3d/2.0); D_r=1.0-C_r
a4.plot(r3d, D_r, 'gold', lw=2.5, label='Normal: D grows with 3D distance')
a4.axhline(0.0, color='cyan', lw=2.5, ls='--', label='Entangled: D=0 for ANY 3D distance')
a4.axhline(2.0, color='red',  lw=2,   ls=':', alpha=0.7, label='D=2: c barrier')
a4.set_xlabel('3D distance r', color='white')
a4.set_ylabel('D_ij (phase distance)', color='white')
a4.set_title('3D distance is SECONDARY\nPhase distance D_ij is PRIMARY\nEntangled: D=0 regardless of r', color='white', fontsize=8)
a4.legend(fontsize=7, facecolor='#0a0a1a', labelcolor='white')
a4.tick_params(colors='white')
for sp in a4.spines.values(): sp.set_edgecolor('gray')

# 5 velocity approaching c
a5=fig.add_subplot(2,3,5); a5.set_facecolor('#0a0a1a')
v_frac=np.linspace(0,0.9999,1000)
D_v=2.0*v_frac**2/(1.0+v_frac**2)
a5.plot(v_frac, D_v, 'gold', lw=2.5, label='D(v) = 2v^2/(1+v^2)')
a5.axhline(2.0, color='red', lw=2, ls='--', label='D=2 at v=c: unreachable')
a5.axvline(1.0, color='red', lw=2, ls=':', alpha=0.7)
a5.fill_between(v_frac, D_v, 2.0, alpha=0.1, color='red')
a5.set_xlabel('v / c', color='white')
a5.set_ylabel('D_ij', color='white')
a5.set_title('Phase distance grows with v\nD->2 as v->c (asymptotic)\nD=2 topologically forbidden', color='white', fontsize=8)
a5.legend(fontsize=7, facecolor='#0a0a1a', labelcolor='white')
a5.tick_params(colors='white')
for sp in a5.spines.values(): sp.set_edgecolor('gray')

# 6 summary
a6=fig.add_subplot(2,3,6); a6.set_facecolor('#0a0a1a'); a6.axis('off')
txt=("WHY c IS THE LIMIT\n"
     "toroidal phase mathematics\n\n"
     "PRIMARY: theta, omega, K\n"
     "SECONDARY: distance, c, v\n\n"
     "D_ij = 1-cos(2*pi*Delta)\n"
     "D_ij in [0,2]  ALWAYS\n\n"
     "D=2: antipodal on torus\n"
     "cos cannot go below -1\n"
     "NOT a postulate. Trig.\n\n"
     "v = |dC/d(Delta)|\n"
     "  = |sin(2*pi*Delta)|\n"
     "v->0 as Delta->0.5\n"
     "propagation stops at D=2\n"
     "this IS the c barrier\n\n"
     "Quantum nonlocality:\n"
     "Entangled: D=0 always\n"
     "3D distance irrelevant\n"
     "C_ij transmits WITHOUT\n"
     "crossing D=2 barrier\n"
     "no violation of c\n\n"
     "Einstein: CANNOT\n"
     "Phase math: WHY")
a6.text(0.03,0.98,txt,transform=a6.transAxes,color='white',fontsize=7.5,
        va='top',family='monospace',
        bbox=dict(boxstyle='round',facecolor='#0a0a1a',edgecolor='red',alpha=0.9))

plt.tight_layout()
png_path=SAVE_PATH+'speed_of_light_phase.png'
plt.savefig(png_path,dpi=150,bbox_inches='tight',facecolor='#0a0a1a')
plt.close()
print(f"\nSaved: {png_path}")

# ---------------------------------------------------------------
# ANIMATION
# ---------------------------------------------------------------
print("Generating animation...")

NF=80
t_a=np.linspace(0,1,NF)
Delta_n=0.5*(1-np.exp(-5*t_a))
Delta_f=0.5*(1-np.exp(-2*t_a))
D_n=1-np.cos(2*np.pi*Delta_n)
D_f=1-np.cos(2*np.pi*Delta_f)
v_n=np.abs(np.sin(2*np.pi*Delta_n))

fig_a=plt.figure(figsize=(14,7))
fig_a.patch.set_facecolor('#0a0a1a')
ttl=fig_a.suptitle('',color='gold',fontsize=10)

def anim(f):
    fig_a.clf()
    fig_a.patch.set_facecolor('#0a0a1a')
    ttl2=fig_a.suptitle('',color='gold',fontsize=10)
    al=fig_a.add_subplot(1,2,1,projection='polar')
    ar=fig_a.add_subplot(1,2,2)
    al.set_facecolor('#0a0a1a'); ar.set_facecolor('#0a0a1a')

    tx=t_a[:f+1]; dn=D_n[:f+1]; df=D_f[:f+1]; vn=v_n[:f+1]*2
    ar.set_xlim(0,1); ar.set_ylim(-0.1,2.2)
    ar.axhline(2.0,color='red',lw=2,ls='--',alpha=0.8,label='D=2 barrier (c)')
    ar.axhline(0.0,color='cyan',lw=1,ls='--',alpha=0.4)
    ar.plot(tx,dn,'gold',lw=2.5,label='D near')
    ar.plot(tx,df,'magenta',lw=2,label='D far')
    ar.plot(tx,vn,'cyan',lw=1.5,ls='--',label='v/c x2')
    ar.set_xlabel('Time',color='white'); ar.set_ylabel('D_ij',color='white')
    ar.legend(fontsize=7,facecolor='#0a0a1a',labelcolor='white')
    ar.tick_params(colors='white')
    for sp in ar.spines.values(): sp.set_edgecolor('gray')

    th_c=np.linspace(0,2*np.pi,300)
    al.plot(th_c,np.ones_like(th_c)*0.9,'gray',lw=0.5,alpha=0.2)
    al.scatter([0],[0.9],c='white',s=200,zorder=10)
    al.plot([0,0],[0,0.9],'white',lw=2)

    th_near=2*np.pi*Delta_n[f]
    col_n=plt.cm.RdYlGn(1.0-D_n[f]/2.0)
    al.scatter([th_near],[0.9],color=col_n,s=150,zorder=10)
    al.plot([0,th_near],[0,0.9],color=col_n,lw=2)

    th_far=2*np.pi*Delta_f[f]
    col_f=plt.cm.RdYlGn(1.0-D_f[f]/2.0)
    al.scatter([th_far],[0.65],color=col_f,s=100,zorder=10)
    al.plot([0,th_far],[0,0.65],color=col_f,lw=1.5)

    th_bar=np.linspace(0,np.pi,100)
    al.plot(th_bar,np.ones_like(th_bar)*1.0,'red',lw=2,ls='--',alpha=0.7)
    al.set_title(f'Phase propagation on torus\n'
                 f'D_near={D_n[f]:.3f}  v/c={v_n[f]:.3f}\n'
                 f'Red arc = c barrier (D=2)',
                 color='white',fontsize=8)
    al.tick_params(colors='white')

    status=("-> APPROACHING c BARRIER" if D_n[f]>1.5 else "propagating")
    ttl2.set_text(f'D={D_n[f]:.3f}  v/c={v_n[f]:.3f}  |  {status}')

an=animation.FuncAnimation(fig_a,anim,frames=NF,interval=80,blit=False)
gif_path=SAVE_PATH+'speed_of_light_phase.gif'
an.save(gif_path,writer='pillow',fps=15,dpi=100,
        savefig_kwargs={'facecolor':'#0a0a1a'})
print(f"Saved: {gif_path}")
plt.close()

if IN_COLAB:
    from google.colab import files
    files.download(gif_path)
    files.download(png_path)
    print("Downloads started.")

print()
print("="*55)
print("FINAL RESULTS")
print("="*55)
print("  D_ij = 1-cos(2*pi*Delta)  in [0,2]")
print("  D=2: torus antipodal point, cos=-1")
print("  v = |sin(2*pi*Delta)| -> 0 at barrier")
print("  c is a TOPOLOGICAL limit. Not Einstein's postulate.")
print()
print("  Quantum nonlocality:")
print("  Entangled: D=0, adjacent in phase space")
print("  Correlation transmits without crossing D=2")
print("  Does not violate c.")
print()
print("  Einstein said CANNOT.")
print("  Phase math says WHY.")
