    logging.basicConfig(level=logging.DEBUG)
        env = gym.envs.make("CartPole-v1")
        p = KNNSARSAAgent(env,
                          np.array([-1.0, -2.0, -1.0, -2.0]),
                          np.array([1.0, 2.0, 1.0, 2.0]))
        p.set_parameters(**{
            'density': 15,
            'lambda': 0.95,
            'k': 4
        })