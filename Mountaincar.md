> def mountaincar_knn():
>     print('Evaluating CartPole with kNNAgent')
>     env = gym.envs.make("MountainCar-v0")
>     p = KNNSARSAAgent(env,
>                       np.array([-1.2, -0.07]),
>                       np.array([0.6, 0.07]),
>                       max_episodes=200,
>                       max_steps=150000
>                       )
>     p.set_parameters(**{
>         'density': 20,
>         'lambda': 0.95,
>         'gamma': 0.99,
>         'k': 6
>     })
>     p.initialize()
>     p.run()