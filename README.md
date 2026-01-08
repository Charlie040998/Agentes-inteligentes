import random
import time
import os
from collections import deque

#Parametros 
TAMANO = 10
NUM_AGENTES = 3 
OBJETIVO_UNIDADES = 20
MAX_CICLOS = 5000 
PAUSA = 0.15 
FRECUENCIA_COMPARTIR = 5 

#Constantes que usaremos para ubicar los elementos del Mapa
VACIO = "."
OBSTACULO = "O"
RECURSO = "R"
NAVE = "N"

#Funciones Utilitarias

def clear_console():
    """Limpia la consola."""
    os.system('cls' if os.name == 'nt' else 'clear') 

def vecinos(pos):
    """Devuelve las posiciones adyacentes (N, S, E, O) dentro del mapa."""
    x, y = pos
    for dx, dy in [(0,1),(1,0),(0,-1),(-1,0)]:
        nx, ny = x+dx, y+dy
        if 0 <= nx < TAMANO and 0 <= ny < TAMANO:
            yield (nx, ny)

def bfs_en_memoria(mapa_conocido, inicio, destino):
    """Calcula el camino más corto (BFS) usando el conocimiento del agente."""
    if inicio == destino:
        return [inicio]
    
    q = deque([inicio])
    prev = {inicio: None}
    
    obstaculos_conocidos = {pos for pos, cont in mapa_conocido.items() if cont == OBSTACULO}

    while q:
        cur = q.popleft()
        for nb in vecinos(cur):
            if nb not in prev and nb not in obstaculos_conocidos:
                if mapa_conocido.get(nb) != OBSTACULO: 
                    prev[nb] = cur
                    if nb == destino:
                        path = [destino]
                        p = cur
                        while p is not None:
                            path.append(p)
                            p = prev[p]
                        return list(reversed(path))
                    q.append(nb)
    return []

#Definicion de Mapa y Recursos (Creamos Mapa)

def crear_mapa():
    """Inicializa el mapa con obstáculos, la nave y recursos."""
    mapa = [[VACIO for _ in range(TAMANO)] for _ in range(TAMANO)]
    nave_pos = (0, 0)
    
    #Obstaculos fijos para evitar generacion aleatoria que pueda bloquear el camino
    obstaculos = [(1,1), (1,2), (2,1), (5,5), (5,6), (6,5), (8,8)]
    for x, y in obstaculos:
         if mapa[x][y] == VACIO and (x,y) != nave_pos:
             mapa[x][y] = OBSTACULO
    
    # Recursos (Cantidades y posiciones)
    recursos = {}
    
    recursos[(9, 9)] = 10
    recursos[(8, 2)] = 7
    recursos[(4, 7)] = 2
    recursos[(2, 8)] = 1
    
    total_generado = sum(recursos.values())
    
    for (x, y), _ in recursos.items():
        mapa[x][y] = RECURSO
        
    mapa[nave_pos[0]][nave_pos[1]] = NAVE
    
    print(f"[INICIO] Meta: {OBJETIVO_UNIDADES} unidades — Total generadas: {total_generado}")
    return mapa, recursos, nave_pos

#Clase del Agente

class Agente:
    def __init__(self, nombre, x, y):
        self.nombre = nombre 
        self.pos = (x, y)
        self.cargando = False 
        self.camino = [] 
        
        self.estado = 'EXPLORAR' 
        self.mapa_conocido = {self.pos: NAVE}
        self.recurso_pendiente = None 
        self.recursos_conocidos = {} 
        self.solicitante_ayuda = None 

    def observar_y_aprender(self, mapa, recursos):
        """Observa la celda actual y vecinas, actualiza memoria."""
        for pos_obs in list(vecinos(self.pos)) + [self.pos]:
            if 0 <= pos_obs[0] < TAMANO and 0 <= pos_obs[1] < TAMANO:
                contenido = mapa[pos_obs[0]][pos_obs[1]]
                
                if contenido == OBSTACULO or contenido == NAVE or pos_obs in recursos:
                    self.mapa_conocido[pos_obs] = contenido
                elif pos_obs not in self.mapa_conocido:
                     self.mapa_conocido[pos_obs] = VACIO
                     
                if pos_obs in recursos and self.mapa_conocido.get(pos_obs) != OBSTACULO:
                     self.recursos_conocidos[pos_obs] = recursos[pos_obs]
                elif pos_obs in self.recursos_conocidos and pos_obs not in recursos:
                    del self.recursos_conocidos[pos_obs]
    
    def compartir_mapa(self, otro_agente):
        """Criterio 4 (Fase 2): Une los diccionarios de conocimiento."""
        otro_agente.mapa_conocido.update(self.mapa_conocido)
        otro_agente.recursos_conocidos.update(self.recursos_conocidos)
    
    def planificar_hacia_conocido(self, destino):
        """Calcula el camino más corto hacia un destino usando el conocimiento del agente."""
        path = bfs_en_memoria(self.mapa_conocido, self.pos, destino)
        if path:
            self.camino = path[1:] if len(path) >= 2 else []
        else:
            self.camino = []

    def movimiento_exploratorio(self, mapa):
        """Criterio 2 (Fase 1) y Criterio 4 (Fase 1): Prioriza no explorado y descubre obstáculos."""
        opciones = list(vecinos(self.pos))
        random.shuffle(opciones)
        
        #Prioridad: Casilla no explorada (no en mapa conocido)
        for next_pos in opciones:
            if next_pos not in self.mapa_conocido:
                
                # Descubrimiento de obstaculo al intentar moverse
                if mapa[next_pos[0]][next_pos[1]] == OBSTACULO:
                    self.mapa_conocido[next_pos] = OBSTACULO 
                    continue 
                    
                self.pos = next_pos
                self.mapa_conocido[next_pos] = VACIO 
                return True
        
        #Si no hay casillas no exploradas, moverse aleatoriamente en area conocida y segura
        for next_pos in opciones:
            if self.mapa_conocido.get(next_pos) != OBSTACULO:
                self.pos = next_pos
                return True
        
        return False 

    def decidir_y_mover(self, mapa, recursos, nave_pos, mision_cumplida, peticiones_ayuda):
        
        self.observar_y_aprender(mapa, recursos)
        x, y = self.pos
        
        #Si la mision esta completa, el agente esta en la nave y esta vacio, debe ir a modo 'ESPERA'.
        if mision_cumplida and (x, y) == nave_pos and not self.cargando:
            self.estado = 'ESPERA'
            return
            
        #Si esta en espera, no hace nada. (solo nos ayudara a terminar la simulacion)
        if self.estado == 'ESPERA':
            return
            
        #Seguir camino planificado
        if self.camino:
            next_pos = self.camino.pop(0)
            
            if self.mapa_conocido.get(next_pos) == OBSTACULO:
                self.camino = []
                return 
                
            self.pos = next_pos
            return

        
        # Misión Cumplida / Cargando -> Ir a Nave
        if mision_cumplida or self.cargando:
            self.estado = 'IR_NAVE'
            self.planificar_hacia_conocido(nave_pos)
            
        # Revisa Peticiones de Ayuda 
        elif peticiones_ayuda and not self.cargando:
            pos_ayuda, solicitante_nombre = peticiones_ayuda[0]
            
            if recursos.get(pos_ayuda, 0) > 0:
                self.estado = 'IR_RECURSO' 
                self.recurso_pendiente = pos_ayuda
                self.solicitante_ayuda = solicitante_nombre
                self.planificar_hacia_conocido(pos_ayuda)
            else:
                peticiones_ayuda.pop(0)

        # Buscar Recursos Conocidos / Ir a recurso pendiente (IR_RECURSO)
        elif self.estado in ['EXPLORAR', 'IR_RECURSO']:
            
            if self.recurso_pendiente and recursos.get(self.recurso_pendiente, 0) > 0:
                 self.estado = 'IR_RECURSO'
                 self.planificar_hacia_conocido(self.recurso_pendiente)
                 
            else:
                 self.recurso_pendiente = None
                 self.solicitante_ayuda = None
                 self.estado = 'EXPLORAR'

                 disponibles = [pos for pos, cant in self.recursos_conocidos.items() if cant > 0]
                 if disponibles:
                     dist_pos = sorted(((abs(x-rx)+abs(y-ry), (rx,ry)) for (rx,ry) in disponibles), key=lambda t: t[0])
                     destino = dist_pos[0][1]
                     self.recurso_pendiente = destino
                     self.estado = 'IR_RECURSO'
                     self.planificar_hacia_conocido(destino)

        # Movimiento Exploratorio (Si aun no tiene un camino y esta en estado EXPLORAR)
        if not self.camino and self.estado == 'EXPLORAR':
            self.movimiento_exploratorio(mapa)
            
#Agente Personalizado

class AgenteEspecial(Agente):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.nombre = "AE" 

    def decidir_y_mover(self, mapa, recursos, nave_pos, mision_cumplida, peticiones_ayuda):
        
        # Comportamiento personalizado: Prioriza la explotación de los recursos mas lejanos conocidos
        if self.estado == 'EXPLORAR' and not self.cargando:
            disponibles = [pos for pos, cant in self.recursos_conocidos.items() if cant > 0]
            
            if disponibles:
                x, y = self.pos
                dist_pos = sorted(((abs(x-rx)+abs(y-ry), (rx,ry)) for (rx,ry) in disponibles), key=lambda t: t[0], reverse=True)
                destino = dist_pos[0][1]
                
                self.recurso_pendiente = destino
                self.estado = 'IR_RECURSO' 
                self.planificar_hacia_conocido(destino)
                
        super().decidir_y_mover(mapa, recursos, nave_pos, mision_cumplida, peticiones_ayuda)

# Simulación Principal

def mostrar_mapa(mapa, agentes, recursos, unidades_en_nave, ciclo):
    """Muestra el estado del mapa en la consola (formato simple)."""
    temp = [fila[:] for fila in mapa]
    
    for (x,y), cant in recursos.items():
        if cant > 0:
            temp[x][y] = f"{RECURSO}{cant}"
        else:
            temp[x][y] = VACIO

    for ag in agentes:
        ax, ay = ag.pos
        temp[ax][ay] = temp[ax][ay].replace(NAVE, "") + ag.nombre 

    clear_console()
    print(f" CICLO: {ciclo} | RECURSOS RECOLECTADOS: {unidades_en_nave}/{OBJETIVO_UNIDADES}")
    print("-" * (TAMANO * 4 + 1))
    for fila in temp:
        print("| " + " | ".join(f"{c: <2}" for c in fila) + " |")
    print("-" * (TAMANO * 4 + 1))
    
    print("\n--- ESTADO DE AGENTES ---")
    peticion_activa = f"({len(peticiones_ayuda)} PETICIONES)" if peticiones_ayuda else ""
    print(f" AGENTES {peticion_activa}:")
    
    for a in agentes:
        carga_str = " (Cargando)" if a.cargando else ""
        ayuda_str = f" | Ayuda: {a.solicitante_ayuda}" if a.solicitante_ayuda else ""
        print(f" - {a.nombre}: {a.estado}{carga_str}{ayuda_str}")


def simular():
    """Función principal que ejecuta la simulación."""
    mapa, recursos, nave_pos = crear_mapa()
    
    agentes = [Agente(f"A{i+1}", nave_pos[0], nave_pos[1]) for i in range(NUM_AGENTES - 1)]
    agentes.append(AgenteEspecial(f"AE", nave_pos[0], nave_pos[1]))
    
    unidades_en_nave = 0
    ciclo = 0
    mision_cumplida = False
    global peticiones_ayuda 
    peticiones_ayuda = [] 

    while ciclo < MAX_CICLOS:
        ciclo += 1
        
        # Colaboracion de mapas
        if ciclo % FRECUENCIA_COMPARTIR == 0:
            for i in range(len(agentes)):
                for j in range(i + 1, len(agentes)):
                    ag1, ag2 = agentes[i], agentes[j]
                    if ag1.pos == ag2.pos or ag2.pos in list(vecinos(ag1.pos)):
                        ag1.compartir_mapa(ag2)
                        ag2.compartir_mapa(ag1)

        # Ciclo de acciones por agente
        for ag in agentes:
            x, y = ag.pos
            
            #Descarga en la nave
            if (x, y) == nave_pos and ag.cargando:
                unidades_en_nave += 1
                ag.cargando = False
                ag.camino = []
                ag.solicitante_ayuda = None 
                
                if mision_cumplida:
                    ag.estado = 'ESPERA' 
                elif ag.recurso_pendiente and recursos.get(ag.recurso_pendiente, 0) > 0:
                    ag.estado = 'IR_RECURSO' 
                else:
                    ag.recurso_pendiente = None
                    ag.estado = 'EXPLORAR'

            # Recolección (A un lado del recurso)
            recurso_cercano_pos = next((nb_pos for nb_pos in vecinos((x, y)) 
                                        if nb_pos in recursos and recursos.get(nb_pos, 0) > 0), None)

            if recurso_cercano_pos and not ag.cargando:
                rx, ry = recurso_cercano_pos
                
                es_recurso_grande = recursos[(rx, ry)] > 2

                # Solicitud de Ayuda
                if es_recurso_grande and ag.estado == 'EXPLORAR': 
                    if (recurso_cercano_pos, ag.nombre) not in peticiones_ayuda:
                        peticiones_ayuda.append((recurso_cercano_pos, ag.nombre))
                    ag.estado = 'IR_RECURSO' 
                    ag.recurso_pendiente = recurso_cercano_pos
                    continue 
                
                # Recoger 1 unidad 
                recursos[(rx, ry)] -= 1
                ag.cargando = True
                ag.camino = []
                
                if recursos[(rx, ry)] > 0:
                    ag.recurso_pendiente = (rx, ry)
                else:
                    ag.recurso_pendiente = None
                    mapa[rx][ry] = VACIO
                    del recursos[(rx, ry)]
                    peticiones_ayuda[:] = [p for p in peticiones_ayuda if p[0] != recurso_cercano_pos]
                    for other in agentes:
                        if recurso_cercano_pos in other.recursos_conocidos:
                            del other.recursos_conocidos[recurso_cercano_pos]
                            
                ag.estado = 'IR_NAVE' 

            # Mover (planificar y avanzar 1 paso internamente)
            ag.decidir_y_mover(mapa, recursos, nave_pos, mision_cumplida, peticiones_ayuda)

        # Mostrar Mapa
        mostrar_mapa(mapa, agentes, recursos, unidades_en_nave, ciclo)
        time.sleep(PAUSA)

        # Verificar finalización de mision o simluacion
        if unidades_en_nave >= OBJETIVO_UNIDADES and not mision_cumplida:
            mision_cumplida = True
            print("\n!!! MISIÓN CUMPLIDA: Agentes deben regresar a la nave. !!!")

        # Condicion de salida: Finaliza cuando todos los agentes estan en la nave en estado 'ESPERA'.
        if mision_cumplida and all(a.pos == nave_pos and a.estado == 'ESPERA' for a in agentes):
            break

    # Final
    if unidades_en_nave >= OBJETIVO_UNIDADES:
        print("\n MISIÓN COMPLETADA: objetivo alcanzado y todos los agentes han regresado a la nave.")
    else:
        print("\n Simulación finalizada sin alcanzar objetivo.")

#Ejecutamos
if __name__ == "__main__":
    simular()
