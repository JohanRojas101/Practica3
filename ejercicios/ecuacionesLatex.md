## Modelado matemático y balance energético

---

Para dimensionar correctamente la etapa de alimentación y verificar en laboratorio que el nodo supera el año de
autonomía sin mantenimiento, es necesario formular las relaciones analíticas que gobiernan su consumo eléctrico, la
estabilidad de la tensión regulada, el alcance radioeléctrico y el procesado de las medidas ambientales.

### Carga eléctrica consumida por ciclo de operación

Dado que el microcontrolador alterna periódicamente entre los estados de $Deep Sleep$, lectura de sensores por bus
I $^2$ C y transmisión RF durante un periodo total $T = 3600$ s, la carga eléctrica acumulada en cada ciclo se obtiene
integrando la corriente instantánea $i(t)$ y discretizándola según los tres modos del perfil de consumo:
$$ Q_{ciclo} = \int_0^T i(t) dt = \sum_{k=1}^3 I_k \Delta t_k $$

donde $Ik$ representa la corriente media y $\Delta t_k$ el tiempo activo de cada estado operativo ($15 \mu A$ durante 3590 s, 12 mA
durante 2 s y 120 mA durante 8 s).

### Transitorio de estabilización en el regulador LDO

Al despertar del modo Deep Sleep para activar el transceptor RF, el condensador de desacoplo $C_{dec}$ situado a la salida
del regulador LDO responde exponencialmente hasta estabilizar la línea de alimentación en $VCC = 3,3 V$ (sin exceder
nunca el límite absoluto de 3,6 V):

$$ v_{c(t)} = V_{CC}(1- e^{-{\frac{t} {R_{LDO} C_{dec}}}}) + V_O e^{-\frac{t} {R_{LDO} C_{dec}}}