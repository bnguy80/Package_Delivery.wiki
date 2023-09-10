Welcome to the Package_Delivery wiki!

https://refactoring.guru/design-patterns/strategy 

#Strategy Interface
class LoadingStrategy(ABC):

    @abstractmethod
    def load_packages(self, packages, graph):
        pass
# Concrete class
class NearestNeighbor(LoadingStrategy):

    def load_packages(self, packages, graph):
        return "Loaded packages using Nearest Neighbor Algorithm"

# Refinement using Two-Opt
class TwoOptRefinement(LoadingStrategy):

    def __init__(self, base_strategy):
        self.base_strategy = base_strategy

    def load_packages(self, packages, graph):
        initial_route = self.base_strategy.load_packages(packages, graph)
        optimized_route = self._apply_two_opt(initial_route, graph)
        return optimized_route

    def _apply_two_opt(self, route, graph):
        # Implementation of the Two-opt algorithm to refine the route
        pass
# Context Class, need to figure out implementation to deal with delivering packages on trucks
class DeliveryManager:

    def __init__(self, strategy: LoadingStrategy):
        self._strategy = strategy

    def set_strategy(self, strategy: LoadingStrategy):
        self._strategy = strategy

    def execute_strategy(self, packages, graph):
        return self._strategy.load_packages(packages, graph)

# Usage
base_strategy = NearestNeighbor()
refined_strategy = TwoOptRefinement(base_strategy)
manager = DeliveryManager(refined_strategy)

manager = DeliveryManager(NearestNeighbor())
manager.set_strategy(Dijkstra())...
