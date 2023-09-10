Welcome to the Package_Delivery wiki!

https://refactoring.guru/design-patterns/strategy 

#Strategy Interface
class LoadingStrategy(ABC):

    @abstractmethod
    def load_packages(self):
        pass
# Concrete class
class NearestNeighbor(LoadingStrategy):

    def load_packages(self):
        return "Loaded packages using Nearest Neighbor Algorithm"

# Context Class, need to figure out implementation to deal with delivering packages on trucks
class DeliveryManager:

    def __init__(self, strategy: LoadingStrategy):
        self._strategy = strategy

    def set_strategy(self, strategy: LoadingStrategy):
        self._strategy = strategy

    def execute_strategy(self):
        return self._strategy.load_packages()

manager = DeliveryManager(NearestNeighbor())
manager.set_strategy(Dijkstra())...
